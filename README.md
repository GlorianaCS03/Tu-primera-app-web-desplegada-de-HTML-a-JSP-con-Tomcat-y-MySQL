# Tu-primera-app-web-desplegada-de-HTML-a-JSP-con-Tomcat-y-MySQL
CREATE DATABASE tienda CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE tienda;
CREATE TABLE productos (
  id INT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  precio DECIMAL(10,2) NOT NULL,
  stock INT NOT NULL
);
Estructura mínima del proyecto web tienda//

css
Copiar código
tienda/
 ├─ registro.jsp    (form + inserción con PreparedStatement)
 ├─ lista.jsp       (consulta y muestra)
 └─ WEB-INF/
     ├─ web.xml      (opcional)
     └─ lib/
         └─ mysql-connector-java-<versión>.jar
Desplegar: empaquete en tienda.war y copie a TOMCAT_HOME/webapps/; iniciar Tomcat (bin/startup.sh o bin\startup.bat) y abrir http://localhost:8080/tienda/registro.jsp.

Fragmentos esenciales (código rápido)
Formulario (en registro.jsp, parte cliente — puede incluirse arriba del JSP)
html
Copiar código
<form action="registro.jsp" method="post">
  Nombre: <input type="text" name="nombre" required><br>
  Precio: <input type="number" step="0.01" name="precio" required><br>
  Stock:  <input type="number" name="stock" required><br>
  <input type="submit" value="Registrar">
</form>
registro.jsp — inserción segura con PreparedStatement
jsp
Copiar código
<%@ page import="java.sql.*" %>
<%
String nombre = request.getParameter("nombre");
String precioStr = request.getParameter("precio");
String stockStr = request.getParameter("stock");

if (nombre != null && precioStr != null && stockStr != null) {
    double precio = Double.parseDouble(precioStr);
    int stock = Integer.parseInt(stockStr);

    String url = "jdbc:mysql://localhost:3306/tienda?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC";
    String user = "root";
    String pass = "TU_CONTRASEÑA";

    try { Class.forName("com.mysql.cj.jdbc.Driver"); } catch (ClassNotFoundException e) { out.println("Driver no encontrado: "+e); }

    String sql = "INSERT INTO productos (nombre, precio, stock) VALUES (?, ?, ?)";
    try (Connection conn = DriverManager.getConnection(url, user, pass);
         PreparedStatement ps = conn.prepareStatement(sql)) {
        ps.setString(1, nombre);
        ps.setDouble(2, precio);
        ps.setInt(3, stock);
        int filas = ps.executeUpdate();
        if (filas > 0) out.println("<p>Producto registrado correctamente. <a href='lista.jsp'>Ver lista</a></p>");
        else out.println("<p>Error al registrar.</p>");
    } catch (SQLException ex) { out.println("<p>Error SQL: "+ex.getMessage()+"</p>"); }
}
%>
lista.jsp — consulta y despliegue
jsp
Copiar código
<%@ page import="java.sql.*" %>
<html><body>
<h2>Productos</h2>
<table border="1">
<tr><th>ID</th><th>Nombre</th><th>Precio</th><th>Stock</th></tr>
<%
String url = "jdbc:mysql://localhost:3306/tienda?useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC";
String user = "root";
String pass = "TU_CONTRASEÑA";
try { Class.forName("com.mysql.cj.jdbc.Driver"); } catch(Exception e) { out.println("Driver no encontrado: "+e); }
String sql = "SELECT id, nombre, precio, stock FROM productos";
try (Connection conn = DriverManager.getConnection(url, user, pass);
     PreparedStatement ps = conn.prepareStatement(sql);
     ResultSet rs = ps.executeQuery()) {
    while (rs.next()) {
        out.println("<tr><td>"+rs.getInt("id")+"</td><td>"+rs.getString("nombre")+"</td><td>"+rs.getDouble("precio")+"</td><td>"+rs.getInt("stock")+"</td></tr>");
    }
} catch (SQLException ex) { out.println("<p>Error SQL: "+ex.getMessage()+"</p>"); }
%>
</table>
</body></html>
Comandos útiles
Empaquetar WAR desde la carpeta que contiene tienda/:

bash
Copiar código
jar -cvf tienda.war -C tienda/ .
