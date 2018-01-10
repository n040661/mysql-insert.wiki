package com.mysql.test;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.SQLException;
import java.util.concurrent.Executor;
import java.util.concurrent.Executors;

/**
 * 批量插入线程类
 * 
 * @author pengjunlin
 * 
 */
public class BatchInsertThread implements Runnable {

	private static String driver = "com.mysql.jdbc.Driver";

	private static String batch_url = "jdbc:mysql://localhost:3306/ascs?useUnicode=true&characterEncoding=utf-8&rewriteBatchedStatements=true";// 要5.1.13以上版本的驱动包

	private static String user = "root";

	private static String password = "root";

	public void run() {
		try {
			batchInsert();
		} catch (ClassNotFoundException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
	}

	public void batchInsert() throws ClassNotFoundException, SQLException {
		long start = System.currentTimeMillis();
		Class.forName("com.mysql.jdbc.Driver");
		Connection connection = DriverManager.getConnection(batch_url, user, password);

		// connection.setAutoCommit(false);
		PreparedStatement cmd = connection.prepareStatement("insert into test2 values(?,?)");

		for (int i = 1; i <= 1000; i++) {// 100万条数据
			cmd.setInt(1, i);
			cmd.setString(2, "test");
			cmd.addBatch();
			if (i % 1000 == 0) {
				cmd.executeBatch();
			}
		}

		// connection.commit();

		cmd.close();
		connection.close();

		long end = System.currentTimeMillis();
		System.out.println("批量插入需要时间:" + (end - start)); // 批量插入需要时间:24675
	}

	public static void main(String[] args) {

		Executor executor = Executors.newFixedThreadPool(1);

		for (int i = 0; i < 1000; i++) {

			executor.execute(new BatchInsertThread());
		}

	}

}
