HttpServlet  --> GenericServlet --> (Servlet + ServletConfig):

* Called by the servlet container to indicate to a servlet that the 
     * servlet is being placed into service.
     *
public void init(ServletConfig config) throws ServletException;
public ServletConfig getServletConfig();
public void service(ServletRequest req, ServletResponse res)throws ServletException, IOException;
public String getServletInfo();
public void destroy();

ServletConfig:

public String getServletName();
public ServletContext getServletContext();
public String getInitParameter(String name);
public Enumeration<String> getInitParameterNames();


HttpServlet


