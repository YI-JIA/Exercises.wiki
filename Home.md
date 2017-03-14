package demo;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.ResultSetMetaData;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

public class ConnectionFactory {
	public static Connection getConn(String driverName, String url, String user, String password) {
		Connection conn = null;
		try {
			Class.forName(driverName);
			conn = DriverManager.getConnection(url, user, password);
			conn.setAutoCommit(false);
		} catch (ClassNotFoundException e) {
			e.printStackTrace();
		} catch (SQLException e) {
			e.printStackTrace();
		}
		return conn;
	}

	public static void closeConn(Connection conn) {
		if (conn != null) {
			try {
				if (!conn.isClosed()) {
					conn.close();
				}
			} catch (SQLException e) {
				// TODO Auto-generated catch block
				e.printStackTrace();
			}
		}
	}

	public static List<Map<String, Object>> queryList(Connection conn, String sql, List<String> params) {
		List<Map<String, Object>> rows = new ArrayList<Map<String, Object>>();
		try {
			PreparedStatement ps = conn.prepareStatement(sql);
			if (params != null) {
				for (int i = 0; i < params.size(); i++) {
					ps.setString(i + 1, params.get(i));
				}
			}
			ResultSet rs = ps.executeQuery();
			ResultSetMetaData rsmd = rs.getMetaData();
			List<String> columnNames = new ArrayList<String>();
			for (int i = 0; i < rsmd.getColumnCount(); i++) {
				columnNames.add(rsmd.getColumnName(i + 1));
			}
			while (rs.next()) {
				Map<String, Object> row = new LinkedHashMap<String, Object>();
				for (String columnName : columnNames) {
					Object value = rs.getObject(columnName);
					row.put(columnName, value);
				}
				rows.add(row);
			}
			rs.close();
			ps.close();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

		return rows;
	}

	public static int update(Connection conn, String sql, List<String> params) {
		int count = -1;
		try {
			PreparedStatement ps = conn.prepareStatement(sql);
			if (params != null) {
				for (int i = 0; i < params.size(); i++) {
					ps.setString(i + 1, params.get(i));
				}
			}
			count = ps.executeUpdate();
			ps.close();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}
		return count;
	}

	public static void main(String[] args) {
		String driverName = "com.mysql.jdbc.Driver";
		String url = "jdbc:mysql://localhost:3306/sqm?useSSL=false";
		String user = "root";
		String password = "root";
		Connection conn = ConnectionFactory.getConn(driverName, url, user, password);
		// String sql = "SELECT m.* FROM sqm.table_material m where
		// m.material_Sn = ?";

		try {
			String sql = "SELECT m.* FROM sqm.table_material m where m.material_Sn in (?, ?)";
			List<String> params = Arrays.asList("22", "1");
			for (Map<String, Object> row : ConnectionFactory.queryList(conn, sql, params)) {
				System.out.println(row.toString());
			}
//			sql = "insert into sqm.table_material(MATERIAL_SN, DIVISION_ID, LDS_ID, MATERIAL_NAME, MODIFICATION_DATE, owner) values(?,?,?,?,?,?)";
//			params = Arrays.asList("23", "1", "103", "insert_name", null, "mike");
//			System.out.println(ConnectionFactory.update(conn, sql, params));
//			conn.commit();

			sql ="UPDATE sqm.table_material SET MODIFICATION_DATE=? WHERE MATERIAL_SN=?";
			params = Arrays.asList("2017-03-05 23:09:40", "23");
			
			System.out.println(ConnectionFactory.update(conn, sql, params));
			conn.commit();
		} catch (SQLException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} finally {
			if (conn != null) {
				try {
					conn.close();
				} catch (SQLException e) {
					e.printStackTrace();
				}
			}
		}
	}
}
