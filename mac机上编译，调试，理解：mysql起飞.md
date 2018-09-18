
git clone --branch mysql-5.6.16 https://github.com/mysql/mysql-server.git && cd mysql-server

下载boost

wget https://nchc.dl.sourceforge.net/project/boost/boost/1.59.0/boost_1_59_0.zip && unzip boost_1_59_0.zip

mkdir mysql-5.6 && mkdir mysql-5.6_data

cmake -DCMAKE_INSTALL_PREFIX=$PWD/mysql-5.6 -DMYSQL_DATADIR=$PWD/mysql-5.6_data -DWITH_BOOST=$PWD/boost_1_59_0 -DMYSQL_TCP_PORT=3306 -DENABLED_LOCAL_INFILE=1 -DWITH_PARTITION_STORAGE_ENGINE=1 -DEXTRA_CHARSETS=all -DDEFAULT_CHARSET=utf8 -DDEFAULT_COLLATION=utf8_general_ci -DMYSQL_UNIX_ADDR=$PWD/mysql-5.6_data/mysql.sock -DWITH_MYISAM_STORAGE_ENGINE=1 -DWITH_INNOBASE_STORAGE_ENGINE=1 -DWITH_MEMORY_STORAGE_ENGINE=1 -DWITH_READLINE=1 -DWITH_DEBUG=1

make -j4 && sudo make install

5.6这个版本有个bug，执行下这个就好 mkdir  mysql-5.6/_data

cd mysql-5.6/bin

5.6执行./scripts/mysql_install_db，  5.7或以上执行./mysqld --initialize。 这样就可以完成初始化特权表这些工作，并教你怎么设初始化密码。

每一代mysql启动参数有些不一样。为了保障兼容性，我们可以先用bin/mysqld_safe启动，然后ps -ef |grep mysqld, 找到mysqld的启动参数X。再设置你的ide以mysqld X --skip-grant-tables 启动mysqld, 并且设置启动之前不要跑CMake或者build(编译时我们还是不要用ide的好)即可root无密码登陆来调试mysqld。 笔者手里的启动方式是：--basedir=/Users/root1/CLionProjects/mysql-server-5.6.16/mysql-server/mysql-5.6 --datadir=/Users/root1/CLionProjects/mysql-server-5.6.16/mysql-server/mysql-5.6/data --plugin-dir=/Users/root1/CLionProjects/mysql-server-5.6.16/mysql-server/mysql-5.6/lib/plugin --log-error=/Users/root1/CLionProjects/mysql-server-5.6.16/mysql-server/mysql-5.6/data/zhuyuandeMacBook-Pro.local.err --pid-file=/Users/root1/CLionProjects/mysql-server-5.6.16/mysql-server/mysql-5.6/data/zhuyuandeMacBook-Pro.local.pid --skip-grant-tables 

注意看
mysqld_main->init_server_components->plugin_register_builtin_and_init_core_se里面遍历引擎检查  

`
      bool is_myisam= !my_strcasecmp(&my_charset_latin1, plugin->name, "MyISAM");
      bool is_innodb= !my_strcasecmp(&my_charset_latin1, plugin->name, "InnoDB");
      if (!is_myisam &&
          (!is_innodb || opt_help) &&
          my_strcasecmp(&my_charset_latin1, plugin->name, "CSV"))
        continue;

      if (plugin_ptr->state != PLUGIN_IS_UNINITIALIZED ||
          plugin_initialize(plugin_ptr))
        goto err_unlock;
`
      
plugin_initialize会通过plugin_type_initialize间接启动ha_initialize_handlerton，再通过plugin->plugin->init 间接启动ha_innodb.cc里的innobase_init（非常巨大的函数哎）

进去先初始化，看有无共享表空间， 
TRX_SYS_SPACE系统表空间是0

最大线程数

`       /* Note that the call srv_boot() also changes the values of`
	`some variables to the units used by InnoDB internally */`

	`/* Set the maximum number of threads which can wait for a semaphore`
	`inside InnoDB: this is the 'sync wait array' size, as well as the`
	`maximum number of threads that can wait in the 'srv_conc array' for`
	`their time to enter InnoDB. */`

	`srv_max_n_threads = 1   /* io_ibuf_thread */`
			    `+ 1 /* io_log_thread */`
			    `+ 1 /* lock_wait_timeout_thread */`
			    `+ 1 /* srv_error_monitor_thread */`
			    `+ 1 /* srv_monitor_thread */`
			    `+ 1 /* srv_master_thread */`
			    `+ 1 /* srv_purge_coordinator_thread */`
			    `+ 1 /* buf_dump_thread */`
			    `+ 1 /* dict_stats_thread */`
			    `+ 1 /* fts_optimize_thread */`
			    `+ 1 /* recv_writer_thread */`
			    `+ 1 /* trx_rollback_or_clean_all_recovered */`
			    `+ 128 /* added as margin, for use of`
				  `InnoDB Memcached etc. */`
			    `+ max_connections`
			    `+ srv_n_read_io_threads`
			    `+ srv_n_write_io_threads`
			    `+ srv_n_purge_threads`
			    `+ srv_n_page_cleaners`
			    `/* FTS Parallel Sort */`
			    `+ fts_sort_pll_degree * FTS_NUM_AUX_INDEX`
			      `* max_connections;`


