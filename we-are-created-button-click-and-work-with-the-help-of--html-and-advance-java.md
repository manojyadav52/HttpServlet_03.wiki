Welcome to the HttpServlet_03 wiki!

//here is code Advance java 

package j.a.v.a;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class MyCalcu  extends HttpServlet {
	
	public void service(HttpServletRequest req,HttpServletResponse res) throws IOException
	{
		int x=Integer.parseInt(req.getParameter("num1"));
		int y=Integer.parseInt(req.getParameter("num2"));
		
		String st=req.getParameter("calcu");
		PrintWriter pw=res.getWriter();
		
		if("sum".equalsIgnoreCase(st))
		{
			int z=x+y;
			pw.println("the sum of value is:"+z);
		}
		if("sub".equalsIgnoreCase(st))
		{
			int z=x-y;
			pw.println("the subtract of value is:"+z);
		}
		if("multi".equalsIgnoreCase(st))
		{
			int z=x*y;
			pw.println("the multiply of value is:"+z);
		}
		if("devid".equalsIgnoreCase(st))
		{
			int z=x/y;
			pw.println("the devied of value  is:"+z);
		}
		if("reminder".equalsIgnoreCase(st))
		{
			int z=x%y;
			pw.println("the reminder of value is:"+z);
		}
	}

}


//here is code html




<!DOCTYPE html>
<html>
<head>
<meta charset="ISO-8859-1">
<title>Insert title here</title>
</head>
<body>
<form method="post" action="connect">
  <h1>Hello Java Developer what are you doing now a days</h1>
  <div>
  Enter Your 1st Number:<input type="text" name="num1"><br><br>
  Enter Your 2nd Number:<input type="text" name="num2"><br><br>
  <input type="submit" name="calcu" value="sum">
  <input type="submit" name="calcu" value="sub">
  <input type="submit" name="calcu" value="multi">
  <input type="submit" name="calcu" value="devid">
  <input type="submit" name="calcu" value="reminder">
  
  </div>
</form>

</body>
</html>


//here is code web.xml


<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns="http://xmlns.jcp.org/xml/ns/javaee" xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd" id="WebApp_ID" version="4.0">
  <display-name>Project_Dynamic_05</display-name>
  <welcome-file-list>
    <welcome-file>index.html</welcome-file>
    <welcome-file>index.jsp</welcome-file>
    <welcome-file>index.htm</welcome-file>
    <welcome-file>default.html</welcome-file>
    <welcome-file>default.jsp</welcome-file>
    <welcome-file>default.htm</welcome-file>
  </welcome-file-list>
  
  <servlet>
  <servlet-name>MyCalcu</servlet-name>
  <servlet-class>j.a.v.a.MyCalcu</servlet-class>
  </servlet>
  <servlet-mapping>
  <servlet-name>MyCalcu</servlet-name>
  <url-pattern>/connect</url-pattern>
  </servlet-mapping>
</web-app>
