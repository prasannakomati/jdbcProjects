# Java Login and Signup Project

This document keeps the supplied code unchanged in its code sections and
explains the purpose of each file in simple English.

## 1. Project structure

``` text
login
├── JRE System Library [JavaSE-21]
├── src/main/java
│   └── login
│       ├── myloginclass.java
│       └── regester.java
├── Server Runtime [Apache Tomcat v9.0]
├── Web App Libraries
├── build
└── src/main
    └── webapp
        ├── META-INF
        ├── WEB-INF
        │   ├── lib
        │   │   └── mysql-connector-j-9.4.0.jar
        │   └── web.xml
        ├── login.jsp
        ├── logout.jsp
        ├── signup.jsp
        └── welcome.jsp
```

The earlier project-structure screenshot showed `register.java`, while
the pasted Java class is named `regester`. The code below preserves the
pasted class name and does not rename it.

## 2. `myloginclass.java`

**Purpose:** This servlet receives the login form details, checks the
email and password in the MySQL `users` table, creates a session after a
successful login, and redirects the user.

``` java
package login;

import java.io.*;
import java.sql.*;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

public class myloginclass extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        String email = request.getParameter("email");
        String password = request.getParameter("password");

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/logindb", "root", "Prasanna@2007");

            PreparedStatement ps = con.prepareStatement(
                "SELECT * FROM users WHERE email=? AND password=?");

            ps.setString(1, email);
            ps.setString(2, password);

            ResultSet rs = ps.executeQuery();

            if (rs.next()) {
                HttpSession session = request.getSession();
                session.setAttribute("userEmail", email);
                response.sendRedirect("welcom.jsp");
            } else {
                out.println("<script>alert('Invalid credentials!'); window.location='login.jsp';</script>");
            }

            con.close();
        } catch (Exception e) {
            e.printStackTrace(out);
        }
    }
}
```

### Simple explanation

-   `doPost()` handles the login form submission.
-   `request.getParameter()` reads the email and password entered by the
    user.
-   `Class.forName()` loads the MySQL JDBC driver.
-   `DriverManager.getConnection()` connects Java to the `logindb`
    database.
-   `PreparedStatement` prepares the SQL query to search for a matching
    email and password.
-   `setString()` supplies the values for the two question marks in the
    query.
-   `executeQuery()` runs the `SELECT` query.
-   `rs.next()` checks whether a matching user record was found.
-   If a record is found, the servlet creates a session, stores the
    email as `userEmail`, and redirects.
-   If no record is found, an alert is displayed and the browser returns
    to `login.jsp`.
-   `con.close()` closes the database connection.

## 3. `regester.java`

**Purpose:** This servlet receives signup details and inserts the new
user's name, email, and password into the MySQL `users` table.

``` java
package login;

import java.io.*;
import java.sql.*;

import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class regester extends HttpServlet {
    private static final long serialVersionUID = 1L;

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        String name = request.getParameter("name");
        String email = request.getParameter("email");
        String password = request.getParameter("password");

        try {
            Class.forName("com.mysql.cj.jdbc.Driver");
            Connection con = DriverManager.getConnection(
                "jdbc:mysql://localhost:3306/logindb", "root", "Prasanna@2007");

            PreparedStatement ps = con.prepareStatement(
                "INSERT INTO users(name, email, password) VALUES (?, ?, ?)");

            ps.setString(1, name);
            ps.setString(2, email);
            ps.setString(3, password);

            int i = ps.executeUpdate();

            if (i > 0) {
                out.println("<script>alert('Signup successful! Please login.'); window.location='login.jsp';</script>");
            } else {
                out.println("<script>alert('Signup failed!'); window.location='signup.jsp';</script>");
            }

            con.close();
        } catch (Exception e) {
            e.printStackTrace(out);
        }
    }
}
```

### Simple explanation

-   `doPost()` handles the signup form submission.
-   `getParameter()` reads the name, email, and password.
-   The JDBC driver is loaded and a connection is made to `logindb`.
-   `PreparedStatement` prepares an `INSERT` query for the `users`
    table.
-   `setString()` places the three form values into the query.
-   `executeUpdate()` runs the insert operation.
-   If the returned value `i` is greater than zero, the signup-success
    alert appears and the browser goes to `login.jsp`.
-   Otherwise, the signup-failed alert appears and the browser goes to
    `signup.jsp`.
-   `con.close()` closes the database connection.

## 4. `web.xml`

**Purpose:** This file configures the web application. It connects
servlet names to Java servlet classes and URL patterns, and sets the
welcome page.

``` xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="https://jakarta.ee/xml/ns/jakartaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="https://jakarta.ee/xml/ns/jakartaee
         https://jakarta.ee/xml/ns/jakartaee/web-app_5_0.xsd"
         version="5.0">

    <servlet>
        <servlet-name>LoginServlet</servlet-name>
        <servlet-class> login.myloginclass</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>LoginServlet</servlet-name>
        <url-pattern>/LoginServlet</url-pattern>
    </servlet-mapping>

    <servlet>
        <servlet-name>SignupServlet</servlet-name>
        <servlet-class>login.regester</servlet-class>
    </servlet>
    <servlet-mapping>
        <servlet-name>SignupServlet</servlet-name>
        <url-pattern>/SignupServlet</url-pattern>
    </servlet-mapping>

    <welcome-file-list>
        <welcome-file>login.jsp</welcome-file>
    </welcome-file-list>
</web-app>
```

### Simple explanation

-   `<web-app>` is the main configuration element.
-   `<servlet>` declares a servlet and gives it a name and Java class.
-   `<servlet-mapping>` connects that servlet name to a URL pattern.
-   `/LoginServlet` is the URL used by the login form.
-   `/SignupServlet` is the URL used by the signup form.
-   `<welcome-file-list>` identifies `login.jsp` as the welcome page.

## 5. `login.jsp`

**Purpose:** This is the login page. It displays fields for email and
password and sends them to `LoginServlet` using the POST method.

``` html
<!DOCTYPE html>
<html>
<head>
    <title>Login Page</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #e6f2ff;
            text-align: center;
            padding-top: 60px;
        }
        h2 {
            color: #333;
        }
        form {
            background-color: #fff;
            display: inline-block;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.1);
        }
        input[type="email"],
        input[type="password"] {
            width: 250px;
            padding: 10px;
            margin: 10px 0;
            border: 1px solid #ccc;
            border-radius: 5px;
        }
        input[type="submit"] {
            background-color: #007BFF;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        input[type="submit"]:hover {
            background-color: #0056b3;
        }
        p {
            margin-top: 20px;
        }
        a {
            color: #007BFF;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <h2>Login</h2>
    <form action="LoginServlet" method="post">
        Email: <input type="email" name="email" required><br><br>
        Password: <input type="password" name="password" required><br><br>
        <input type="submit" value="Login">
    </form>
    <p>Don't have an account? <a href="signup.jsp">Sign up here</a></p>
</body>
</html>
```

### Simple explanation

-   The HTML creates the login page.
-   The CSS inside `<style>` controls the page's appearance.
-   The form sends the entered details to `LoginServlet`.
-   `method="post"` sends the form data using HTTP POST.
-   `name="email"` and `name="password"` are the parameter names read by
    the servlet.
-   `required` makes the browser require each field before submission.
-   The signup link opens `signup.jsp`.

## 6. `logout.jsp`

**Purpose:** This JSP page displays a logout-success message.

``` jsp
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
<h1> logout successfull!!</h1>
</body>
</html>
```

### Simple explanation

-   The JSP directive sets the page language and character encoding.
-   The HTML creates the page.
-   The `<h1>` element displays the logout-success message.

## 7. `signup.jsp`

**Purpose:** This is the signup page. It collects a user's name, email,
and password and sends them to `SignupServlet` using POST.

``` html
<!DOCTYPE html>
<html>
<head>
    <title>Signup Page</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
            text-align: center;
            padding-top: 50px;
        }
        h2 {
            color: #333;
        }
        form {
            background-color: #fff;
            display: inline-block;
            padding: 30px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
        }
        input[type="text"],
        input[type="email"],
        input[type="password"] {
            width: 250px;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #ccc;
            border-radius: 4px;
        }
        input[type="submit"] {
            background-color: #4CAF50;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
        }
        input[type="submit"]:hover {
            background-color: #45a049;
        }
        p {
            margin-top: 20px;
        }
        a {
            color: #4CAF50;
            text-decoration: none;
        }
        a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <h2>Signup</h2>
    <form action="SignupServlet" method="post">
        Name: <input type="text" name="name" required><br><br>
        Email: <input type="email" name="email" required><br><br>
        Password: <input type="password" name="password" required><br><br>
        <input type="submit" value="Signup">
    </form>
    <p>Already have an account? <a href="login.jsp">Login here</a></p>
</body>
</html>
```

### Simple explanation

-   The HTML creates the signup page.
-   The CSS controls its appearance.
-   The form sends the user's details to `SignupServlet`.
-   The three input names are `name`, `email`, and `password`.
-   The servlet reads those exact parameter names.
-   The login link opens `login.jsp`.

## 8. `welcome.jsp`

**Purpose:** This JSP checks whether a session contains a logged-in
user's email. If no email is found, it redirects to the login page.
Otherwise, it displays a welcome message and a logout form.

``` jsp
<%@ page import="javax.servlet.http.*,javax.servlet.*" %>
<%
    HttpSession session1 = request.getSession(false);
    String userEmail = (session1 != null) ? (String) session1.getAttribute("userEmail") : null;
    if (userEmail == null)
    {
        response.sendRedirect("login.jsp");
    }
%>
<!DOCTYPE html>
<html>
<head>
    <title>Welcome</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
            text-align: center;
            padding-top: 80px;
        }
        h2 {
            color: #2c3e50;
            font-size: 28px;
        }
        p {
            font-size: 18px;
            color: #34495e;
            margin-bottom: 30px;
        }
        form {
            display: inline-block;
        }
        input[type="submit"] {
            background-color: #e74c3c;
            color: white;
            padding: 10px 20px;
            border: none;
            border-radius: 6px;
            font-size: 16px;
            cursor: pointer;
        }
        input[type="submit"]:hover {
            background-color: #c0392b;
        }
    </style>
</head>
<body>
    <h2>Welcome, <%= userEmail %>!</h2>
    <p>You have successfully logged in.</p>
    <form action="logout.jsp" method="post">
        <input type="submit" value="Logout">
    </form>
</body>
</html>
```

### Simple explanation

-   `request.getSession(false)` checks for an existing session without
    creating a new one.
-   `getAttribute("userEmail")` reads the email stored during login.
-   If the session or email is missing, the page redirects to
    `login.jsp`.
-   `<%= userEmail %>` displays the email in the welcome heading.
-   The logout form sends the browser to `logout.jsp`.

## 9. Overall project flow

1.  The application opens `login.jsp`.
2.  A new user can click the signup link and open `signup.jsp`.
3.  The signup form sends the details to `SignupServlet`.
4.  `regester.java` inserts the details into the MySQL `users` table.
5.  After successful signup, the user is redirected to `login.jsp`.
6.  The login form sends the email and password to `LoginServlet`.
7.  `myloginclass.java` checks the credentials in MySQL.
8.  If the credentials match, the servlet creates a session and
    redirects to the welcome page.
9.  `welcome.jsp` checks the session and displays the user's email.
10. The Logout button opens `logout.jsp`.

## 10. Items to verify separately (code above is not changed)

These are observations from the supplied project text, not edits to the
code:

-   **Welcome-page filename mismatch:** The login servlet redirects to
    `welcom.jsp`, but the shown project structure and supplied page
    filename are `welcome.jsp`. Verify the actual filename and intended
    redirect.
-   **Servlet API and server compatibility:** The Java files import
    `javax.servlet.*`, while `web.xml` declares Jakarta EE 5.0. The
    project screenshot shows Tomcat 9.0. These versions/APIs should be
    checked together before running the application.
-   **Logout behavior:** The supplied `logout.jsp` only displays a
    message. The shown code does not invalidate the session, so it does
    not itself perform a complete session logout.
-   **Database credential:** The Java files contain a hard-coded
    database password. If it is a real password, keep it private and
    change it if it has been exposed.

No source code has been corrected or rewritten in this document. The
explanations describe the supplied code as written.
