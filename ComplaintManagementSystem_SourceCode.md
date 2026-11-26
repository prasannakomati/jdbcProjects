# Complaint Management System – Complete Source Code

## 1. Project Overview

This is a **Java web application** (Servlets + JSP + MySQL) that lets users register, log in and submit complaints, while an admin can log in, view all complaints, change their status and delete them.

**How it works in simple words:**

- **JSP / HTML pages** are what the user sees in the browser (forms, tables, dashboards).
- **Servlets** are Java classes that receive the form data, talk to the database and decide which page to show next.
- **`DBConnection`** gives every servlet a connection to the MySQL database.
- **MySQL database** (`complaint`) stores users, admins and complaints. From the code, the tables used are `users`, `admin` and `complaints`.

---

## 2. Project Structure

```text
complaintManagementSystem/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── project/
│       │           ├── admin/
│       │           │   ├── AdminDashboardServlet.java
│       │           │   ├── AdminDeleteComplaint.java
│       │           │   ├── AdminLoginServlet.java
│       │           │   ├── AdminLogOut.java
│       │           │   ├── Adminviewcomplaints.java
│       │           │   └── UpdateStatusServlet.java
│       │           ├── model/
│       │           │   └── Complaint.java
│       │           ├── user/
│       │           │   ├── AddComplaintServlet.java
│       │           │   ├── DeleteComplaintServlet.java
│       │           │   ├── UserLoginServlet.java
│       │           │   ├── UserlogOut.java
│       │           │   ├── UserRegistrationServlet.java
│       │           │   ├── UserUpdateServlet.java
│       │           │   └── ViewUserComplaintsServlet.java
│       │           └── util/
│       │               └── DBConnection.java
│       └── webapp/
│           ├── META-INF/
│           │   └── MANIFEST.MF
│           ├── WEB-INF/
│           │   ├── lib/
│           │   │   └── mysql-connector-j-9.4.0.jar   (library, not included below)
│           │   └── web.xml
│           ├── addComplaint.jsp
│           ├── adminDashboard.jsp
│           ├── adminLogin.jsp
│           ├── adminviewcomplaints.jsp
│           ├── index.jsp
│           ├── login.jsp
│           ├── signupuser.html
│           ├── updateUserComplaints.jsp
│           ├── userDashboard.jsp
│           └── viewComplaints.jsp
├── build/                      (compiled .class files, generated – not included below)
│   └── classes/com/project/... 
├── .classpath, .project        (Eclipse project files – not included below)
└── .settings/                  (Eclipse settings – not included below)
```

> Only real source and configuration files are included below. Compiled `.class` files (`build/`), the MySQL driver `.jar`, and Eclipse IDE files (`.classpath`, `.project`, `.settings/`) are not source code, so they are left out.

---

## 3. File Index

1. `java/com/project/util/DBConnection.java`
2. `java/com/project/model/Complaint.java`
3. `java/com/project/user/UserRegistrationServlet.java`
4. `java/com/project/user/UserLoginServlet.java`
5. `java/com/project/user/AddComplaintServlet.java`
6. `java/com/project/user/ViewUserComplaintsServlet.java`
7. `java/com/project/user/UserUpdateServlet.java`
8. `java/com/project/user/DeleteComplaintServlet.java`
9. `java/com/project/user/UserlogOut.java`
10. `java/com/project/admin/AdminLoginServlet.java`
11. `java/com/project/admin/AdminDashboardServlet.java`
12. `java/com/project/admin/Adminviewcomplaints.java`
13. `java/com/project/admin/UpdateStatusServlet.java`
14. `java/com/project/admin/AdminDeleteComplaint.java`
15. `java/com/project/admin/AdminLogOut.java`
16. `webapp/index.jsp`
17. `webapp/signupuser.html`
18. `webapp/login.jsp`
19. `webapp/userDashboard.jsp`
20. `webapp/addComplaint.jsp`
21. `webapp/viewComplaints.jsp`
22. `webapp/updateUserComplaints.jsp`
23. `webapp/adminLogin.jsp`
24. `webapp/adminDashboard.jsp`
25. `webapp/adminviewcomplaints.jsp`
26. `webapp/WEB-INF/web.xml`
27. `webapp/META-INF/MANIFEST.MF`

---

## 4. Source Code


### Model & Utility

#### 1. `java/com/project/util/DBConnection.java`

**What it does:** Creates the connection to the MySQL database (`complaint` on localhost, port 3306). Every servlet calls `DBConnection.getConnection()` whenever it needs to read or write data.

```java
package com.project.util;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DBConnection {
	
	public static Connection getConnection() {
		
		Connection con = null;
		
		try 
		{
			Class.forName("com.mysql.cj.jdbc.Driver");
			try 
			{
				con = DriverManager.getConnection("jdbc:mysql://localhost:3306/complaint","root","Prasanna@2007");
			} 
			catch (SQLException e)
			{
				e.printStackTrace();
			}
		} 
		catch (ClassNotFoundException e) 
		{
			e.printStackTrace();
		}
		return con;
	}
	

}
```

#### 2. `java/com/project/model/Complaint.java`

**What it does:** A simple data class (JavaBean) that holds one complaint: id, username, title and status. The admin dashboard uses it to carry the recent complaints list to the JSP page.

```java
package com.project.model;

public class Complaint {
    private int id;
    private String username;
    private String title;
    private String status;

    public int getId() { return id; }
    public void setId(int id) { this.id = id; }

    public String getUsername() { return username; }
    public void setUsername(String username) { this.username = username; }

    public String getTitle() { return title; }
    public void setTitle(String title) { this.title = title; }

    public String getStatus() { return status; }
    public void setStatus(String status) { this.status = status; }
}
```


### User Servlets (Java)

#### 3. `java/com/project/user/UserRegistrationServlet.java`

**What it does:** Handles the sign-up form. It takes name, email and password and inserts a new row into the `users` table, then shows a success message and sends the user to the login page.

```java
package com.project.user;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.SQLException;

import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.project.util.DBConnection;
@WebServlet("/UserRegistrationServlet")
public class UserRegistrationServlet extends HttpServlet
{

	 /**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	 protected void doPost(HttpServletRequest req,HttpServletResponse res) throws IOException
	 {
		 
		 try {
		 
		 Connection con = DBConnection.getConnection();
		 
		
			PreparedStatement ps = con.prepareStatement("insert into users(name,email,password) values(?,?,?)");
		
		   ps.setString(1, req.getParameter("name"));
		   ps.setString(2, req.getParameter("email"));
		   ps.setString(3, req.getParameter("password"));
		   
		   int rows = ps.executeUpdate();
		   
		    if(rows>0)
		    {
		    	res.getWriter().print("<script>alert('SUCCESSFULLY YOU CREATED A ACCOUNT');window.location='login.jsp';</script>");
		    }
		    
		    else 
		    	res.getWriter().print("not successfully regester");

		 
		 } catch (SQLException e) {
			 
			e.printStackTrace();
			
			res.getWriter().print(e.getMessage());
		}
		 
		 
		 
	 }
	
	
	
}
```

#### 4. `java/com/project/user/UserLoginServlet.java`

**What it does:** Handles the user login form. It checks the email and password in the `users` table. If they match, it saves the user's id in the session and opens the user dashboard. If not, it shows an "invalid credentials" message.

```java
package com.project.user;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;

import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.project.util.DBConnection;
@WebServlet("/UserLoginServlet")
public class UserLoginServlet extends HttpServlet
{

	 /**
	 * 
	 */
	private static final long serialVersionUID = 1L;

	 protected void doPost(HttpServletRequest req,HttpServletResponse res) throws IOException
	 {
		 
		 try {
		 
		 Connection con = DBConnection.getConnection();
		 
		
			PreparedStatement ps = con.prepareStatement("select * from users where email = ? and password = ?");
		
		   
		   ps.setString(1, req.getParameter("email"));
		   ps.setString(2, req.getParameter("password"));
		   
		   ResultSet rs = ps.executeQuery();
		   // 2️⃣ Check login
           if (rs.next())
           {

               // 3️⃣ Get userId from DB
               int userId = rs.getInt("user_id");

               // 4️⃣ Create session and set userId
               HttpSession session = req.getSession();
               session.setAttribute("userId", userId);

		    
		    	res.getWriter().print("<script>alert('SUCCESSFULLY login ');window.location='userDashboard.jsp';</script>");
		    }
		    
		    else 
		    	res.getWriter().print("<script>alert('invalid credintials ');window.location='login.jsp';</script>");

		 
		 } catch (SQLException e) {
			 
			e.printStackTrace();
			
			res.getWriter().print(e.getMessage());
		}
		 
		 
		 
	 }
	
	
	
}
```

#### 5. `java/com/project/user/AddComplaintServlet.java`

**What it does:** Saves a new complaint. It reads the title and description from the form, gets the logged-in user's id from the session, and inserts the complaint into the `complaints` table with the status "Pending".

```java
package com.project.user;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.project.util.DBConnection;

@WebServlet("/AddComplaintServlet")
public class AddComplaintServlet extends HttpServlet {

    private static final long serialVersionUID = 1L;

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {

        // Get form data
        String title = req.getParameter("title");
        String description = req.getParameter("description");

        // Get logged-in user id from session
        HttpSession session = req.getSession(false);

        if (session == null || session.getAttribute("userId") == null) {
            res.sendRedirect("login.html");
            return;
        }

        int userId = (int) session.getAttribute("userId");

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(
                 "INSERT INTO complaints (user_id, title, discription, status) VALUES (?, ?, ?, ?)")) {

            ps.setInt(1, userId);
            ps.setString(2, title);
            ps.setString(3, description);
            ps.setString(4, "Pending");

            ps.executeUpdate();

            // Redirect after success
            res.sendRedirect("userDashboard.jsp");

        } catch (Exception e) {
            e.printStackTrace();
            res.getWriter().println("Error while adding complaint");
        }
    }
}
```

#### 6. `java/com/project/user/ViewUserComplaintsServlet.java`

**What it does:** Fetches all complaints that belong to the logged-in user from the database and sends them to `viewComplaints.jsp` to be displayed. It is reached through the `/view` URL.

```java
package com.project.user;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.util.ArrayList;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

import com.project.util.DBConnection;

@WebServlet("/view")
public class ViewUserComplaintsServlet extends HttpServlet {

    private static final long serialVersionUID = 1L;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse res)
            throws ServletException, IOException {

        // 1️⃣ Get the session
        HttpSession session = req.getSession(false);
        if(session == null || session.getAttribute("userId") == null) {
            res.sendRedirect("login.html"); // user not logged in
            return;
        }

        // 2️⃣ Get logged-in userId
        int userId = (int) session.getAttribute("userId");

        // 3️⃣ List to store complaints
        List<String[]> complaints = new ArrayList<>();

        try (Connection con = DBConnection.getConnection();
             PreparedStatement ps = con.prepareStatement(
                 "SELECT complaint_id, title, discription, status FROM complaints WHERE user_id = ?")) {

            ps.setInt(1, userId);

            ResultSet rs = ps.executeQuery();

            while(rs.next()) {
            	// Part 1: Get values from database
            	String id = rs.getString("complaint_id");
            	String title = rs.getString("title");
            	String description = rs.getString("discription");
            	String status = rs.getString("status");

            	// Part 2: Store values into list
            	String[] complaint = { id, title, description, status };
            	
            	
            	complaints.add(complaint);

            }

            // 4️⃣ Forward to JSP
            req.setAttribute("complaints", complaints);
            
            
            req.getRequestDispatcher("viewComplaints.jsp").forward(req, res);

        } catch (Exception e) {
            e.printStackTrace();
            res.getWriter().println("Error while fetching complaints");
        }
    }
}
```

#### 7. `java/com/project/user/UserUpdateServlet.java`

**What it does:** Updates the title and description of one of the user's own complaints (the `WHERE` condition checks both the complaint id and the user id). Afterwards it redirects back to the complaints list.

```java
package com.project.user;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;

@WebServlet("/Updateuser")
public class UserUpdateServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        HttpSession session = request.getSession(false);

        if (session == null) {
            response.sendRedirect("userLogin.jsp");
            return;
        }

        Integer userId = (Integer) session.getAttribute("userId");

        String complaintId = request.getParameter("complaintId");
        String title = request.getParameter("title");
        String description = request.getParameter("description");

        try {
            Connection con = DBConnection.getConnection();

            String sql = "UPDATE complaints SET title=?, discription=? WHERE complaint_id=? AND user_id=?";
            PreparedStatement ps = con.prepareStatement(sql);

            ps.setString(1, title);
            ps.setString(2, description);
            ps.setInt(3, Integer.parseInt(complaintId));
            ps.setInt(4, userId);

            ps.executeUpdate();

            con.close();

            response.sendRedirect("view");

        } catch (Exception e) {
            e.printStackTrace();
            response.getWriter().println("Update Failed: " + e.getMessage());
        }
    }
}
```

#### 8. `java/com/project/user/DeleteComplaintServlet.java`

**What it does:** Deletes one complaint of the logged-in user (only if the complaint belongs to that user). It is reached through the `/kk` URL and then redirects back to the complaints list.

```java
package com.project.user;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;

@WebServlet("/kk")
public class DeleteComplaintServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        HttpSession session = request.getSession(false);

        if (session == null || session.getAttribute("userId") == null) {
            response.sendRedirect("userLogin.jsp");
            return;
        }

        int complaintId = Integer.parseInt(request.getParameter("complaintId"));
        int userId = (Integer) session.getAttribute("userId");

        try {
            Connection con = DBConnection.getConnection();

            // Delete only that specific complaint of that user
            String sql = "DELETE FROM complaints WHERE complaint_id=? AND user_id=?";
            PreparedStatement ps = con.prepareStatement(sql);
            ps.setInt(1, complaintId);
            ps.setInt(2, userId);

            ps.executeUpdate();

            ps.close();
            con.close();

            // Go back to servlet which reloads complaints list
            response.sendRedirect("view");

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

#### 9. `java/com/project/user/UserlogOut.java`

**What it does:** Logs the user out by destroying the session, then redirects to the home page (`index.jsp`). It is reached through the `/logout` URL.

```java
package com.project.user;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

@WebServlet("/logout")
public class UserlogOut extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        HttpSession session = request.getSession(false);

        if (session != null) {
            session.invalidate();   // destroy the session
        }

        response.sendRedirect("index.jsp");  // go to login page
    }
}
```


### Admin Servlets (Java)

#### 10. `java/com/project/admin/AdminLoginServlet.java`

**What it does:** Handles the admin login form. It checks the username and password in the `admin` table. On success it stores the admin in the session and goes to the dashboard servlet; on failure it goes back to the login page with an error.

```java
package com.project.admin;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;

@WebServlet("/AdminLoginServlet")
public class AdminLoginServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String username = request.getParameter("username");
        String password = request.getParameter("password");

        try {
            Connection con = DBConnection.getConnection();

            String sql = "SELECT * FROM admin WHERE username=? AND password=?";
            PreparedStatement ps = con.prepareStatement(sql);
            ps.setString(1, username);
            ps.setString(2, password);

            ResultSet rs = ps.executeQuery();

            if (rs.next()) {
                // ✅ Login success
                HttpSession session = request.getSession();
                session.setAttribute("admin", username);

                // ✅ Redirect to Dashboard SERVLET
                response.sendRedirect("AdminDashboardServlet");

            } else {
                response.sendRedirect("adminLogin.jsp?error=invalid");
            }

        } catch (Exception e) {
            e.printStackTrace();
            response.sendRedirect("adminLogin.jsp?error=server");
        }
    }
}
```

#### 11. `java/com/project/admin/AdminDashboardServlet.java`

**What it does:** Prepares the data for the admin dashboard: total complaints, total users, resolved count, pending count, and the 5 most recent complaints (with the user's name). It then forwards everything to `adminDashboard.jsp`.

```java
package com.project.admin;

import java.io.IOException;
import java.sql.*;
import java.util.ArrayList;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;
import com.project.model.Complaint; // Model class

@WebServlet("/AdminDashboardServlet")
public class AdminDashboardServlet extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        try (Connection con = DBConnection.getConnection()) {

            // Total complaints
            int totalComplaints = 0;
            try (PreparedStatement ps = con.prepareStatement("SELECT COUNT(*) FROM complaints");
                 ResultSet rs = ps.executeQuery()) {
                if (rs.next()) totalComplaints = rs.getInt(1);
            }

            // Total users
            int totalUsers = 0;
            try (PreparedStatement ps = con.prepareStatement("SELECT COUNT(*) FROM users");
                 ResultSet rs = ps.executeQuery()) {
                if (rs.next()) totalUsers = rs.getInt(1);
            }

            // Resolved complaints
            int resolved = 0;
            try (PreparedStatement ps = con.prepareStatement(
                    "SELECT COUNT(*) FROM complaints WHERE status='Resolved'");
                 ResultSet rs = ps.executeQuery()) {
                if (rs.next()) resolved = rs.getInt(1);
            }

            // Pending complaints
            int pending = 0;
            try (PreparedStatement ps = con.prepareStatement(
                    "SELECT COUNT(*) FROM complaints WHERE status='Pending'");
                 ResultSet rs = ps.executeQuery()) {
                if (rs.next()) pending = rs.getInt(1);
            }

            // Recent 5 complaints
            List<Complaint> recentComplaints = new ArrayList<>();
            String recentSql = "SELECT c.complaint_id, u.name, c.title, c.status " +
                               "FROM complaints c " +
                               "JOIN users u ON c.user_id = u.user_id " +
                               "ORDER BY c.complaint_id DESC LIMIT 5";

            try (PreparedStatement ps = con.prepareStatement(recentSql);
                 ResultSet rs = ps.executeQuery()) {
                while (rs.next()) {
                    Complaint c = new Complaint();
                    c.setId(rs.getInt("complaint_id"));   // corrected
                    c.setUsername(rs.getString("name"));  // corrected
                    c.setTitle(rs.getString("title"));
                    c.setStatus(rs.getString("status"));
                    recentComplaints.add(c);
                }
            }

            // Send attributes to JSP
            request.setAttribute("totalComplaints", totalComplaints);
            request.setAttribute("totalUsers", totalUsers);
            request.setAttribute("resolved", resolved);
            request.setAttribute("pending", pending);
            request.setAttribute("recentComplaints", recentComplaints);

            request.getRequestDispatcher("adminDashboard.jsp").forward(request, response);

        } catch (Exception e) {
            e.printStackTrace();
            response.getWriter().println("Error: " + e.getMessage());
        }
    }
}
```

#### 12. `java/com/project/admin/Adminviewcomplaints.java`

**What it does:** Fetches every complaint in the system (id, user id, title, description, status) and forwards the list to `adminviewcomplaints.jsp`. It is reached through the `/AdminViewComplaints` URL.

```java
package com.project.admin;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.util.ArrayList;
import java.util.List;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;

@WebServlet("/AdminViewComplaints")
public class Adminviewcomplaints extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        List<String[]> complaints = new ArrayList<>();

        try {
            Connection con = DBConnection.getConnection();

            String query = "SELECT complaint_id, user_id, title, discription, status FROM complaints";
            PreparedStatement ps = con.prepareStatement(query);
            ResultSet rs = ps.executeQuery();

            while (rs.next()) {
                String[] row = new String[5];
                row[0] = rs.getString("complaint_id");
                row[1] = rs.getString("user_id");
                row[2] = rs.getString("title");
                row[3] = rs.getString("discription");
                row[4] = rs.getString("status");

                complaints.add(row);
            }

            request.setAttribute("complaints", complaints);
            request.getRequestDispatcher("adminviewcomplaints.jsp").forward(request, response);

        } catch (Exception e) {
            e.printStackTrace();
            response.getWriter().println("Error fetching complaints"+e.getMessage());
        }
    }
}
```

#### 13. `java/com/project/admin/UpdateStatusServlet.java`

**What it does:** Changes the status of a complaint (for example Pending, In Process, Resolved). After updating, it returns to either the dashboard or the complaints list, depending on where the request came from.

```java
package com.project.admin;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;

@WebServlet("/UpdateComplaintStatus")
public class UpdateStatusServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String complaintId = request.getParameter("complaintId");
        String status = request.getParameter("status");
        String source = request.getParameter("source"); // optional, default to dashboard

//        if (source == null || source.isEmpty()) {
//            source = "dashboard";
//        }

        try (Connection con = DBConnection.getConnection()) {

            // Update complaint status
            String sql = "UPDATE complaints SET status=? WHERE complaint_id=?";
            PreparedStatement ps = con.prepareStatement(sql);
            ps.setString(1, status);
            ps.setInt(2, Integer.parseInt(complaintId));
            ps.executeUpdate();

            // Redirect depending on source
            if ("dashboard".equalsIgnoreCase(source)) {
                response.sendRedirect("AdminDashboardServlet");
            } else {
                response.sendRedirect("AdminViewComplaints");
            }

        } catch (Exception e) {
            e.printStackTrace();
            response.getWriter().println("Update Failed: " + e.getMessage());
        }
    }
}
```

#### 14. `java/com/project/admin/AdminDeleteComplaint.java`

**What it does:** Lets the admin delete any complaint by its id. After deleting, it returns to either the dashboard or the complaints list, depending on where the request came from. It is reached through the `/delete` URL.

```java
package com.project.admin;

import java.io.IOException;
import java.sql.Connection;
import java.sql.PreparedStatement;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

import com.project.util.DBConnection;

@WebServlet("/delete")
public class AdminDeleteComplaint extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String complaintId = request.getParameter("complaintId");
        String source = request.getParameter("source"); // dashboard or viewcomplaints

        try (Connection con = DBConnection.getConnection()) {

            // Delete complaint from database
            String sql = "DELETE FROM complaints WHERE complaint_id=?";
            PreparedStatement ps = con.prepareStatement(sql);
            ps.setInt(1, Integer.parseInt(complaintId));
            ps.executeUpdate();

            // Redirect depending on source
            if ("dashboard".equalsIgnoreCase(source)) {
                response.sendRedirect("AdminDashboardServlet");
            } else {
                response.sendRedirect("AdminViewComplaints");
            }

        } catch (Exception e) {
            e.printStackTrace();
            response.getWriter().println("Delete Failed: " + e.getMessage());
        }
    }
}
```

#### 15. `java/com/project/admin/AdminLogOut.java`

**What it does:** Logs the admin out by destroying the session and redirecting to `adminLogin.jsp`.

```java
package com.project.admin;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.*;

@WebServlet("/AdminLogoutServlet")
public class AdminLogOut extends HttpServlet {

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // Invalidate the current session
        HttpSession session = request.getSession(false); // get existing session, don't create new
        if (session != null) {
            session.invalidate();
        }

        // Redirect to admin login page
        response.sendRedirect("adminLogin.jsp");
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doGet(request, response);
    }
}
```


### Web Pages (JSP / HTML)

#### 16. `webapp/index.jsp`

**What it does:** The home (landing) page. It shows a welcome card with buttons for User Login, User Registration and Admin Login.

```jsp
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Complaint Management System</title>

<style>
/* Reset */
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:"Segoe UI", Arial, sans-serif;
}

/* Header */
header{
    background:#0d6efd;
    color:#fff;
    padding:15px 40px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

header h2{
    font-size:22px;
}

.nav-buttons a{
    color:white;
    text-decoration:none;
    margin-left:15px;
    padding:8px 14px;
    border-radius:6px;
    transition:0.3s;
}

.nav-buttons a:hover{
    background:rgba(255,255,255,0.2);
}

.nav-buttons .admin{
    background:#dc3545;
}

/* Body */
body{
    background:#f4f6f9;
}

/* Main Section */
.main{
    height:calc(100vh - 70px);
    display:flex;
    justify-content:center;
    align-items:center;
}

/* Card */
.main-card{
    background:white;
    width:420px;
    padding:45px 35px;
    text-align:center;
    border-radius:12px;
    box-shadow:0 10px 25px rgba(0,0,0,0.15);
    animation:fadeIn 1s ease;
}

.main-card h1{
    color:#0d6efd;
    margin-bottom:12px;
}

.main-card p{
    color:#555;
    font-size:15px;
    margin-bottom:30px;
}

/* Buttons */
.buttons{
    display:flex;
    flex-direction:column;
    gap:15px;
}

.buttons a{
    text-decoration:none;
    padding:12px;
    border-radius:6px;
    font-weight:bold;
    color:white;
    transition:0.3s;
}

.login{
    background:#0d6efd;
}

.signup{
    background:#198754;
}

.admin-btn{
    background:#dc3545;
}

.buttons a:hover{
    transform:translateY(-3px);
    opacity:0.95;
}

/* Animation */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}

/* Mobile */
@media(max-width:480px){
    .main-card{
        width:90%;
    }
}
</style>
</head>

<body>

<header>
    <h2>Complaint Management System</h2>
    <div class="nav-buttons">
        <a href="login.jsp">Login</a>
        <a href="signupuser.html">Sign Up</a>
        <a href="adminLogin.html" class="admin">Admin Login</a>
    </div>
</header>

<div class="main">
    <div class="main-card">
        <h1>Welcome</h1>
        <p>Please login or create an account to raise and track complaints</p>

        <div class="buttons">
            <a href="login.jsp" class="login">User Login</a>
            <a href="signupuser.html" class="signup">User Registration</a>
            <a href="adminLogin.jsp" class="admin-btn">Admin Login</a>
        </div>
    </div>
</div>

</body>
</html>
```

#### 17. `webapp/signupuser.html`

**What it does:** The registration page. A form that asks for full name, email and password and sends them to `UserRegistrationServlet`.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Create New Account | Complaint Management System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:"Segoe UI", Arial, sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#0d6efd,#20c997);
}

/* Registration Card */
.card{
    background:white;
    width:400px;
    padding:40px 30px;
    border-radius:12px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
    animation:fadeIn 0.8s ease;
}

/* Title */
.card h2{
    text-align:center;
    color:#0d6efd;
    margin-bottom:25px;
}

/* Form */
.form-group{
    margin-bottom:18px;
}

.form-group label{
    font-size:14px;
    display:block;
    margin-bottom:6px;
    color:#333;
}

.form-group input{
    width:100%;
    padding:10px;
    border:1px solid #ccc;
    border-radius:6px;
    outline:none;
}

.form-group input:focus{
    border-color:#0d6efd;
}

/* Button */
.btn{
    width:100%;
    padding:12px;
    background:#0d6efd;
    border:none;
    color:white;
    font-weight:bold;
    border-radius:6px;
    cursor:pointer;
    transition:0.3s;
}

.btn:hover{
    background:#0b5ed7;
}

/* Back / Login link */
.back{
    text-align:center;
    margin-top:15px;
}

.back a{
    text-decoration:none;
    font-size:13px;
    color:#0d6efd;
}

.back a:hover{
    text-decoration:underline;
}

/* Animation */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<div class="card">
    <h2>Create New Account</h2>

    <form action="UserRegistrationServlet" method="post">

        <div class="form-group">
            <label>Full Name</label>
            <input type="text" name="name" placeholder="Enter your name" required>
        </div>

        <div class="form-group">
            <label>Email</label>
            <input type="email" name="email" placeholder="Enter your email" required>
        </div>

        <div class="form-group">
            <label>Password</label>
            <input type="password" name="password" placeholder="Enter your password" required>
        </div>

        <button type="submit" class="btn">Register</button>
    </form>

    <div class="back">
        Already have an account? <a href="login.jsp">Login here</a>
    </div>
</div>

</body>
</html>
```

#### 18. `webapp/login.jsp`

**What it does:** The user login page. A form for email and password that is sent to `UserLoginServlet`. It also has links to sign up and to go back home.

```jsp
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>User Login | Complaint Management</title>

<!-- Icons -->
<link href="https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#3a0ca3,#7209b7,#f72585);
    background-size:400% 400%;
    animation:bgMove 12s infinite alternate;
}

/* Background animation */
@keyframes bgMove{
    0%{background-position:left;}
    100%{background-position:right;}
}

/* Glass Card */
.login-card{
    width:360px;
    padding:40px 30px;
    border-radius:20px;
    background:rgba(255,255,255,0.08);
    backdrop-filter:blur(20px);
    box-shadow:0 25px 45px rgba(0,0,0,0.3);
    text-align:center;
    color:white;
    animation:fadeIn 0.8s ease;
}

@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}

/* Avatar circle */
.avatar{
    width:90px;
    height:90px;
    margin:0 auto 20px;
    border-radius:50%;
    background:rgba(255,255,255,0.15);
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:40px;
    box-shadow:0 0 25px rgba(255,255,255,0.3);
}

.avatar i{
    color:white;
}

/* Title */
.login-card h2{
    margin-bottom:5px;
}

.login-card p{
    font-size:13px;
    color:#ddd;
    margin-bottom:25px;
}

/* Input box */
.input-box{
    position:relative;
    margin-bottom:18px;
}

.input-box input{
    width:100%;
    padding:12px 40px 12px 12px;
    border:none;
    outline:none;
    border-bottom:2px solid rgba(255,255,255,0.4);
    background:transparent;
    color:white;
}

.input-box input::placeholder{
    color:#ddd;
}

.input-box i{
    position:absolute;
    right:10px;
    top:50%;
    transform:translateY(-50%);
    color:#ddd;
}

/* Button */
.btn{
    width:100%;
    padding:12px;
    margin-top:10px;
    border:none;
    border-radius:30px;
    background:linear-gradient(135deg,#ff006e,#3a86ff);
    color:white;
    font-weight:bold;
    letter-spacing:1px;
    cursor:pointer;
    transition:0.3s;
}

.btn:hover{
    transform:translateY(-3px);
    box-shadow:0 10px 25px rgba(0,0,0,0.4);
}

/* Links */
.links{
    margin-top:20px;
    font-size:13px;
}

.links a{
    color:#fff;
    text-decoration:none;
    opacity:0.8;
}

.links a:hover{
    opacity:1;
    text-decoration:underline;
}
</style>
</head>

<body>

<div class="login-card">

    <div class="avatar">
        <i class='bx bxs-user'></i>
    </div>

    <h2>User Login</h2>
    <p>Access your Complaint Dashboard</p>

    <form action="UserLoginServlet" method="post">

        <div class="input-box">
            <input type="email" name="email" placeholder="Email ID" required>
            <i class='bx bx-envelope'></i>
        </div>

        <div class="input-box">
            <input type="password" name="password" placeholder="Password" required>
            <i class='bx bx-lock'></i>
        </div>

        <button type="submit" class="btn">LOGIN</button>
    </form>

    <div class="links">
        <p><a href="signupuser.html">Create Account</a></p>
        <p><a href="index.jsp">Back to Home</a></p>
    </div>

</div>

</body>
</html>
```

#### 19. `webapp/userDashboard.jsp`

**What it does:** The user's home screen after login. It has two cards: one to add a new complaint and one to view existing complaints, plus a Logout button.

```jsp
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>User Dashboard | Complaint Management System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:"Segoe UI", Arial, sans-serif;
}

body{
    background:#f4f6f9;
}

/* Header */
header{
    background:#0d6efd;
    color:white;
    padding:15px 30px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

header h2{
    font-size:20px;
}

header a{
    color:white;
    text-decoration:none;
    background:#dc3545;
    padding:8px 14px;
    border-radius:5px;
}

/* Main Container */
.main{
    height:calc(100vh - 60px);
    display:flex;
    justify-content:center;
    align-items:center;
}

/* Dashboard Card */
.dashboard{
    width:700px;
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:30px;
    animation:fadeIn 0.8s ease;
}

/* Option Card */
.card{
    background:white;
    padding:40px 25px;
    text-align:center;
    border-radius:12px;
    box-shadow:0 10px 25px rgba(0,0,0,0.15);
    transition:0.3s;
}

.card:hover{
    transform:translateY(-6px);
}

.card h3{
    color:#0d6efd;
    margin-bottom:10px;
}

.card p{
    font-size:14px;
    color:#555;
    margin-bottom:20px;
}

/* Button */
.card a{
    display:inline-block;
    text-decoration:none;
    padding:10px 20px;
    border-radius:6px;
    color:white;
    font-weight:bold;
}

.add{
    background:#198754;
}

.view{
    background:#0d6efd;
}

.card a:hover{
    opacity:0.9;
}

/* Animation */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}

/* Mobile */
@media(max-width:768px){
    .dashboard{
        width:90%;
        grid-template-columns:1fr;
    }
}
</style>
</head>

<body>

<header>
    <h2>User Dashboard</h2>
    <a href="logout">Logout</a>
</header>

<div class="main">
    <div class="dashboard">

        <!-- Add Complaint -->
        <div class="card">
            <h3>Add Complaint</h3>
            <p>Submit a new complaint easily</p>
            <a href="addComplaint.jsp" class="add">Add Complaint</a>
        </div>

        <!-- View Complaints -->
        <div class="card">
            <h3>View Complaints</h3>
            <p>Track status of your complaints</p>
            <a href="view" class="view">View Complaints</a>
        </div>

    </div>
</div>

</body>
</html>
```

#### 20. `webapp/addComplaint.jsp`

**What it does:** The form where a user writes a new complaint (title and description). The form is sent to `AddComplaintServlet`.

```jsp
<%@ page contentType="text/html; charset=UTF-8" language="java" %>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Add Complaint</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI', sans-serif;
}

body{
    background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
    min-height:100vh;
    padding:40px;
}

/* Container */
.container{
    max-width:600px;
    margin:auto;
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 15px 35px rgba(0,0,0,0.25);
    animation:fadeIn 0.7s ease;
}

h2{
    text-align:center;
    margin-bottom:25px;
    color:#0f172a;
}

/* Form */
form{
    display:flex;
    flex-direction:column;
}

label{
    margin-bottom:5px;
    font-weight:bold;
    color:#0f172a;
}

input[type="text"], textarea{
    padding:10px;
    margin-bottom:20px;
    border:1px solid #ccc;
    border-radius:6px;
    font-size:14px;
}

textarea{
    resize: vertical;
}

/* Buttons */
.submit-btn{
    padding:10px 20px;
    background:#16a34a;
    border:none;
    color:white;
    border-radius:6px;
    cursor:pointer;
    font-size:14px;
    font-weight:bold;
    transition:0.3s;
}

.submit-btn:hover{
    background:#15803d;
}

.back-btn{
    padding:8px 18px;
    background:#2563eb;
    color:white;
    border:none;
    border-radius:6px;
    font-size:14px;
    cursor:pointer;
    text-decoration:none;
    display:inline-block;
    margin-top:15px;
}

.back-btn:hover{
    background:#1d4ed8;
}

/* Animation */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<div class="container">
    <h2>📝 Add New Complaint</h2>

    <form action="AddComplaintServlet" method="post">
        <label for="title">Title</label>
        <input type="text" id="title" name="title" placeholder="Enter complaint title" required>

        <label for="description">Description</label>
        <textarea id="description" name="description" placeholder="Describe your complaint..." rows="5" required></textarea>

        <button type="submit" class="submit-btn">Submit Complaint</button>
    </form>

    <a href="adminDashboard.jsp" class="back-btn">← Back to Dashboard</a>
</div>

</body>
</html>
```

#### 21. `webapp/viewComplaints.jsp`

**What it does:** Shows the logged-in user's complaints in a table (ID, title, description, status) with Delete and Update buttons for each row. Redirects away if the user is not logged in.

```jsp
<%@ page import="java.util.*" %>
<%@ page session="true" %>

<%
    Integer userId = (Integer) session.getAttribute("userId");
    if (userId == null) {
        response.sendRedirect("userLogin.jsp");
        return;
    }

    List<String[]> complaints = (List<String[]>) request.getAttribute("complaints");
%>

<!DOCTYPE html>
<html>
<head>
<title>My Complaints</title>

<style>
body{
    font-family: Arial, sans-serif;
    margin:0;
    background:#f4f6f9;
}

/* Header */
.header{
    background:#6610f2;
    color:white;
    padding:15px 30px;
    display:flex;
    justify-content:space-between;
    align-items:center;
}

.header h2{
    margin:0;
}

.header-buttons a{
    text-decoration:none;
}

.header-buttons button{
    margin-left:10px;
    padding:8px 15px;
    border:none;
    border-radius:5px;
    cursor:pointer;
    font-weight:bold;
}

.home-btn{
    background:#198754;
    color:white;
}

.logout-btn{
    background:#dc3545;
    color:white;
}

/* Table */
.container{
    padding:30px;
}

table{
    width:100%;
    border-collapse:collapse;
    background:white;
}

th, td{
    padding:12px;
    border:1px solid #ddd;
    text-align:center;
}

th{
    background:#6610f2;
    color:white;
}

.delete-btn{
    background:#dc3545;
    color:white;
    padding:6px 10px;
    border:none;
    border-radius:5px;
    cursor:pointer;
}

.update-btn{
    background:#0d6efd;
    color:white;
    padding:6px 10px;
    border:none;
    border-radius:5px;
    cursor:pointer;
}
</style>

<script>
function confirmDelete(){
    return confirm("Are you sure you want to delete this complaint?");
}
</script>

</head>

<body>

<!-- HEADER -->
<div class="header">
    <h2>My Complaints</h2>

    <div class="header-buttons">
        <!-- If dashboard is JSP -->
        <a href="userDashboard.jsp">
            <button class="home-btn">Home</button>
        </a>

        <!-- If logout servlet -->
        <a href="logout">
            <button class="logout-btn">Logout</button>
        </a>
    </div>
</div>

<div class="container">

<table>
<tr>
    <th>ID</th>
    <th>Title</th>
    <th>Description</th>
    <th>Status</th>
    <th>Action</th>
</tr>

<%
if (complaints != null && complaints.size() > 0) {
    for(String[] c : complaints){
%>
<tr>
    <td><%=c[0]%></td>
    <td><%=c[1]%></td>
    <td><%=c[2]%></td>
    <td><%=c[3]%></td>
    <td>

        <!-- DELETE -->
        <form action="kk" method="post"
              onsubmit="return confirmDelete();" style="display:inline;">
            <input type="hidden" name="complaintId" value="<%=c[0]%>">
            <button type="submit" class="delete-btn">Delete</button>
        </form>

        <!-- UPDATE -->
        <form action="updateUserComplaints.jsp" method="get"
              style="display:inline;">
            <input type="hidden" name="complaintId" value="<%=c[0]%>">
            <input type="hidden" name="title" value="<%=c[1]%>">
            <input type="hidden" name="description" value="<%=c[2]%>">
            <button type="submit" class="update-btn">Update</button>
        </form>

    </td>
</tr>
<%
    }
} else {
%>
<tr>
    <td colspan="5">No complaints found.</td>
</tr>
<%
}
%>

</table>

</div>

</body>
</html>
```

#### 22. `webapp/updateUserComplaints.jsp`

**What it does:** A form that is pre-filled with a complaint's current title and description so the user can edit them. It is submitted to `UserUpdateServlet`.

```jsp
<%@ page session="true" %>

<%
Integer userId = (Integer) session.getAttribute("userId");
if (userId == null) {
    response.sendRedirect("userLogin.jsp");
    return;
}

String complaintId = request.getParameter("complaintId");
String title = request.getParameter("title");
String description = request.getParameter("description");
%>

<!DOCTYPE html>
<html>
<head>
<title>Update Complaint</title>

<style>
*{
    box-sizing:border-box;
}

body{
    margin:0;
    height:100vh;
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg,#667eea,#764ba2);
    display:flex;
    align-items:center;
    justify-content:center;
}

/* Card */
.container{
    background:white;
    width:420px;
    padding:30px;
    border-radius:12px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
    animation:fadeIn 0.6s ease-in-out;
}

/* Heading */
h2{
    text-align:center;
    margin-bottom:20px;
    color:#333;
}

/* Labels */
label{
    font-weight:600;
    color:#444;
}

/* Inputs */
input, textarea{
    width:100%;
    padding:10px;
    margin-top:6px;
    margin-bottom:15px;
    border:1px solid #ccc;
    border-radius:6px;
    outline:none;
    transition:0.3s;
}

input:focus, textarea:focus{
    border-color:#667eea;
    box-shadow:0 0 5px rgba(102,126,234,0.5);
}

/* Button */
button{
    width:100%;
    background:#667eea;
    color:white;
    padding:10px;
    border:none;
    border-radius:6px;
    font-size:16px;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    background:#5a67d8;
    transform:scale(1.03);
}

/* Back link */
.back{
    display:block;
    text-align:center;
    margin-top:15px;
    text-decoration:none;
    color:#667eea;
    font-weight:600;
}

.back:hover{
    text-decoration:underline;
}

/* Animation */
@keyframes fadeIn{
    from{
        opacity:0;
        transform:translateY(20px);
    }
    to{
        opacity:1;
        transform:translateY(0);
    }
}
</style>
</head>

<body>

<div class="container">
    <h2>Update Complaint</h2>

    <form action="Updateuser" method="post">
        <input type="hidden" name="complaintId" value="<%=complaintId%>">

        <label>Title</label>
        <input type="text" name="title" value="<%=title%>" required>

        <label>Description</label>
        <textarea name="description" rows="4" required><%=description%></textarea>

        <button type="submit">Update Complaint</button>
    </form>

    <a class="back" href="view">← Back to Complaints</a>
</div>

</body>
</html>
```

#### 23. `webapp/adminLogin.jsp`

**What it does:** The admin login page. A form for username and password that is sent to `AdminLoginServlet`.

```jsp
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Admin Login | Complaint Management System</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:"Segoe UI", Arial, sans-serif;
}

body{
    height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
    background:linear-gradient(135deg,#0d6efd,#6610f2);
}

.card{
    background:white;
    width:380px;
    padding:40px 30px;
    border-radius:12px;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
    animation:fadeIn 0.8s ease;
}

.card h2{
    text-align:center;
    color:#6610f2;
    margin-bottom:25px;
}

.form-group{
    margin-bottom:18px;
}

.form-group label{
    font-size:14px;
    display:block;
    margin-bottom:6px;
    color:#333;
}

.form-group input{
    width:100%;
    padding:10px;
    border:1px solid #ccc;
    border-radius:6px;
    outline:none;
}

.form-group input:focus{
    border-color:#6610f2;
}

.btn{
    width:100%;
    padding:12px;
    background:#6610f2;
    border:none;
    color:white;
    font-weight:bold;
    border-radius:6px;
    cursor:pointer;
    transition:0.3s;
}

.btn:hover{
    background:#520dc2;
}

.back{
    text-align:center;
    margin-top:15px;
}

.back a{
    text-decoration:none;
    font-size:13px;
    color:#6610f2;
}

.back a:hover{
    text-decoration:underline;
}

@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<div class="card">
    <h2>Admin Login</h2>

    <form action="AdminLoginServlet" method="post">

        <!-- Username instead of Email -->
        <div class="form-group">
            <label>Username</label>
            <input type="text" name="username" placeholder="Enter admin username" required>
        </div>

        <div class="form-group">
            <label>Password</label>
            <input type="password" name="password" placeholder="Enter password" required>
        </div>

        <button type="submit" class="btn">Login</button>
    </form>

    <div class="back">
        <a href="index.jsp">← Back to Home</a>
    </div>
</div>

</body>
</html>
```

#### 24. `webapp/adminDashboard.jsp`

**What it does:** The admin dashboard. It shows summary cards (users, complaints, pending, resolved) and a table of the 5 most recent complaints where the admin can change the status or delete a complaint.

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8" import="java.util.List, com.project.model.Complaint"%>
<%
List<Complaint> complaints = (List<Complaint>) request.getAttribute("recentComplaints");
%>
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Admin Dashboard</title>
<style>
/* Global */
* {
    margin: 0; 
    padding: 0; 
    box-sizing: border-box; 
    font-family: Segoe UI, Arial, sans-serif;
}
body {
    display: flex; 
    background: #f4f6f9;
}

/* Sidebar */
.sidebar {
    width: 230px; 
    height: 100vh; 
    background: linear-gradient(180deg,#0d6efd,#6f42c1); 
    color: white; 
    padding: 20px;
}
.sidebar h2 {
    text-align: center; 
    margin-bottom: 30px;
}
.sidebar a {
    display: block; 
    color: white; 
    text-decoration: none; 
    padding: 10px; 
    border-radius: 6px; 
    margin-bottom: 8px; 
    transition: 0.3s;
}
.sidebar a:hover {
    background: rgba(255,255,255,0.2);
}

/* Main */
.main {
    flex: 1; 
    padding: 20px;
}
.topbar {
    display: flex; 
    justify-content: space-between; 
    align-items: center; 
    margin-bottom: 20px;
}
.topbar h1 {
    color: #333;
}
.logout {
    background: #dc3545; 
    color: white; 
    padding: 6px 12px; 
    border: none; 
    border-radius: 6px; 
    cursor: pointer; 
    font-size: 13px;
}

/* Cards */
.card {
    display: inline-block; 
    width: 23%; 
    margin: 1%; 
    background: white; 
    padding: 15px; 
    border-radius: 12px; 
    box-shadow: 0 5px 15px rgba(0,0,0,0.1); 
    vertical-align: top;
}
.card h3 {
    color: #555; 
    margin-bottom: 8px;
}
.card p {
    font-size: 24px; 
    font-weight: bold; 
    color: #0d6efd;
}
@media(max-width: 900px) { 
    .card { width: 48%; margin: 1%; } 
}
@media(max-width: 600px) { 
    .card { width: 100%; margin-bottom: 10px; } 
}

/* Table */
.table-box {
    background: white; 
    padding: 15px; 
    border-radius: 12px; 
    box-shadow: 0 5px 15px rgba(0,0,0,0.1);
    max-width: 900px; 
    margin: 0 auto; /* Center table */
}
.table-wrapper {
    max-height: 350px; 
    overflow-y: auto;
}
table {
    width: 100%; 
    border-collapse: collapse; 
    font-size: 13px;
}
th, td {
    padding: 6px 8px; 
    text-align: left; 
    border-bottom: 1px solid #ddd; 
    vertical-align: middle;
}
th {
    background: #0d6efd; 
    color: white; 
    position: sticky; 
    top: 0;
}
tr:hover {
    background: #f1f1f1;
}

/* Dropdown & Action Buttons */
.status-select {
    padding: 3px 5px;
    font-size: 12px;
    border-radius: 4px;
    width: 100%;
    margin-bottom: 2px;
}

.action-container {
    display: flex;
    flex-direction: column;
    gap: 4px; /* Slightly bigger gap */
}

.action-btn {
    padding: 5px 6px;
    font-size: 12px;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    width: 100%;
}

/* Update button - Green */
.edit {
    background: #28a745;
    color: white;
}
.edit:hover {
    background: #218838;
}

/* Delete button - Red */
.delete {
    background: #dc3545;
    color: white;
}
.delete:hover {
    background: #b91c1c;
}

/* Back Button */
.back-btn {
    padding: 6px 12px; 
    background: #2563eb; 
    color: white; 
    border: none; 
    border-radius: 6px; 
    font-size: 13px; 
    cursor: pointer; 
    text-decoration: none; 
    display: inline-block; 
    margin-top: 15px;
}
.back-btn:hover {
    background: #1d4ed8;
}
</style>
</head>
<body>

<div class="sidebar">
    <h2>Admin Panel</h2>
    <a href="#">Dashboard</a>
    <a href="AdminViewComplaints">View Complaints</a>
    <a href="#">Manage Users</a>
    <a href="#">Reports</a>
    <a href="#">Settings</a>
</div>

<div class="main">

    <!-- Topbar -->
    <div class="topbar">
        <h1>Admin Dashboard</h1>
        <a href="AdminLogoutServlet"><button class="logout">Logout</button></a>
    </div>

    <!-- Stats Cards -->
    <div class="card">
        <h3>Total Users</h3>
        <p><%= request.getAttribute("totalUsers") %></p>
    </div>
    <div class="card">
        <h3>Total Complaints</h3>
        <p><%= request.getAttribute("totalComplaints") %></p>
    </div>
    <div class="card">
        <h3>Pending</h3>
        <p><%= request.getAttribute("pending") %></p>
    </div>
    <div class="card">
        <h3>Resolved</h3>
        <p><%= request.getAttribute("resolved") %></p>
    </div>

    <!-- Recent Complaints Table -->
    <div class="table-box">
        <h2>Recent Complaints</h2>
        <div class="table-wrapper">
        <table>
            <tr>
                <th>ID</th>
                <th>User</th>
                <th>Title</th>
                <th>Status</th>
                <th>Action</th>
            </tr>

            <% if (complaints != null && !complaints.isEmpty()) {
                for (Complaint c : complaints) { %>
            <tr>
                <td><%= c.getId() %></td>
                <td><%= c.getUsername() %></td>
                <td><%= c.getTitle() %></td>
                <td>
                    <form action="UpdateComplaintStatus" method="post">
                        <input type="hidden" name="complaintId" value="<%= c.getId() %>">
                        <input type="hidden" name="source" value="dashboard">
                        <select name="status" class="status-select">
                            <option value="Pending" <%= "Pending".equals(c.getStatus()) ? "selected" : "" %>>Pending</option>
                            <option value="In Process" <%= "In Process".equals(c.getStatus()) ? "selected" : "" %>>In Process</option>
                            <option value="Resolved" <%= "Resolved".equals(c.getStatus()) ? "selected" : "" %>>Resolved</option>
                        </select>
                </td>
                <td>
                        <div class="action-container">
                            <button type="submit" class="action-btn edit">Update</button>
                    </form>
                            <form action="delete" method="post" onsubmit="return confirm('Are you sure you want to delete this complaint?');">
                                <input type="hidden" name="complaintId" value="<%= c.getId() %>">
                                <input type="hidden" name="source" value="dashboard">
                                <button type="submit" class="action-btn delete">Delete</button>
                            </form>
                        </div>
                </td>
            </tr>
            <% } } else { %>
            <tr>
                <td colspan="5" style="text-align:center;padding:10px;font-weight:bold;">No complaints found</td>
            </tr>
            <% } %>

        </table>
        </div>
    </div>

</div>
</body>
</html>
```

#### 25. `webapp/adminviewcomplaints.jsp`

**What it does:** The admin's full complaints table (all users' complaints) with a status dropdown, an Update button and a Delete button for each complaint.

```jsp
<%@ page import="java.util.*" %>

<%
List<String[]> complaints = (List<String[]>) request.getAttribute("complaints");
%>

<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Admin | Manage Complaints</title>

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Segoe UI',sans-serif;
}

body{
    background:linear-gradient(135deg,#0f2027,#203a43,#2c5364);
    min-height:100vh;
    padding:40px;
}

/* Container */
.container{
    max-width:1150px;
    margin:auto;
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 15px 35px rgba(0,0,0,0.25);
    animation:fadeIn 0.7s ease;
}

h2{
    text-align:center;
    margin-bottom:25px;
    color:#0f172a;
}

/* Table */
table{
    width:100%;
    border-collapse:collapse;
}

th{
    background:linear-gradient(135deg,#2563eb,#1d4ed8);
    color:white;
    padding:14px;
    font-size:14px;
}

td{
    padding:12px;
    border-bottom:1px solid #e5e7eb;
    font-size:14px;
}

tr:hover{
    background:#f1f5f9;
}

/* Dropdown */
select{
    padding:6px;
    border-radius:6px;
    border:1px solid #ccc;
    font-size:13px;
}

/* Update Button */
.update-btn{
    padding:7px 14px;
    background:#16a34a;
    border:none;
    color:white;
    border-radius:6px;
    cursor:pointer;
    font-size:13px;
    font-weight:bold;
    margin-right:5px;
}

.update-btn:hover{
    background:#15803d;
}

/* Delete Button */
.delete-btn{
    padding:7px 14px;
    background:#dc2626;
    border:none;
    color:white;
    border-radius:6px;
    cursor:pointer;
    font-size:13px;
    font-weight:bold;
}

.delete-btn:hover{
    background:#b91c1c;
}

/* Back Button */
.back-btn{
    padding:8px 18px;
    background:#2563eb;
    color:white;
    border:none;
    border-radius:6px;
    font-size:14px;
    cursor:pointer;
    text-decoration:none;
    display:inline-block;
    margin-top:20px;
}

.back-btn:hover{
    background:#1d4ed8;
}

/* Animation */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(20px);}
    to{opacity:1; transform:translateY(0);}
}
</style>
</head>

<body>

<div class="container">
    <h2>📋 Admin Complaint Control Panel</h2>

    <table>
        <tr>
            <th>ID</th>
            <th>User ID</th>
            <th>Title</th>
            <th>Description</th>
            <th>Status</th>
            <th>Actions</th>
        </tr>

        <%
        if (complaints != null && complaints.size() > 0) {
            for(String[] c : complaints){
        %>
        <tr>
            <td><%=c[0]%></td>
            <td><%=c[1]%></td>
            <td><%=c[2]%></td>
            <td><%=c[3]%></td>

            <td>
                <form action="UpdateComplaintStatus" method="post" style="display:inline;">
                    <input type="hidden" name="complaintId" value="<%=c[0]%>">
                    <select name="status">
                        <option <%=c[4].equals("Pending")?"selected":""%>>Pending</option>
                        <option <%=c[4].equals("In Progress")?"selected":""%>>In Progress</option>
                        <option <%=c[4].equals("Resolved")?"selected":""%>>Resolved</option>
                    </select>
            </td>

            <td>
                    <button type="submit" class="update-btn">Update</button>
                </form>

               <form action="delete" method="post"
              onsubmit="return confirmDelete();" style="display:inline;">
              
            <input type="hidden" name="complaintId" value="<%=c[0]%>">
            <button type="submit" class="delete-btn">Delete</button>
        </form>

            </td>
        </tr>
        <%
            }
        } else {
        %>
        <tr>
            <td colspan="6" style="text-align:center;padding:20px;font-weight:bold;">
                No complaints found
            </td>
        </tr>
        <%
        }
        %>
    </table>

    <!-- Back to Dashboard Button -->
    <a href="AdminDashboardServlet" class="back-btn">← Back to Dashboard</a>

</div>

<script>
function confirmDelete() {
    return confirm("Are you sure you want to delete this complaint?");
}
</script>

</body>
</html>
```


### Configuration

#### 26. `webapp/WEB-INF/web.xml`

**What it does:** The web application's deployment descriptor. Here it sets the project display name and the list of welcome (default) files the server should look for, such as `index.html` and `index.jsp`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" id="WebApp_ID" version="4.0">
  <display-name>complaintManagementSystem</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>index.xhtml</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
    <welcome-file>default.xhtml</welcome-file>
  </welcome-file-list>
</web-app>
```

#### 27. `webapp/META-INF/MANIFEST.MF`

**What it does:** A standard Java manifest file created by Eclipse when the project is packaged. It only contains the manifest version and an empty class path.

```text
Manifest-Version: 1.0
Class-Path: 
```
