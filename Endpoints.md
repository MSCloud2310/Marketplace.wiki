<h3>GET</h3>
<table>
  <tr>
    <th>Ruta</th>
    <th>Definicion</th>
  </tr>
  <tr>
    <td>GET /users</td>
    <td>Obtener todos los usuarios</td>
  </tr>
  <tr>
    <td>GET /users/clients/{client_id}</td>
    <td>Obtener usuario por id</td>
  </tr>
  <tr>
    <td>GET /users/providers/{provider_id}</td>
    <td>Obtener proveedor por id</td>
  </tr>
  <tr>
    <td>GET /users/providers</td>
    <td>Obtener todos los proveedores</td>
  </tr>
  <tr>
    <td>GET /users/clients</td>
    <td>Obtener todos los clientes</td>
  </tr>
  <tr>
    <td>GET /services</td>
    <td>Obtener todos los servicios</td>
  </tr>
  <tr>
    <td>GET /services/{service_id}</td>
    <td>Obtener un servicio por id</td>
  </tr>
  <tr>
    <td>GET /contents</td>
    <td>Obtener todos los contenidos</td>
  </tr>
  <tr>
    <td>GET /contents/{type}</td>
    <td>Obtener contenidos por tipo</td>
  </tr>
  <tr>
    <td>GET /users/clients/{client_id}/cart</td>
    <td>Obtener el carrito de compras de un cliente</td>
  </tr>
  <tr>
    <td>GET /users/clients/{client_id}/services_purchased</td>
    <td>Obtener todos los servicios que el cliente ha adquirido</td>
  </tr>
  <tr>
    <td>GET /users/clients/{client_id}/services_purchased/{service_id}</td>
    <td>Obtener servicios adquiridos por ID</td>
  </tr>
  <tr>
    <td>GET /users/providers/{provider_id}/services</td>
    <td>Obtener todos los servicios de un proveedor</td>
  </tr>
</table>
<h3>POST</h3>
<table>
  <tr>
    <th>Ruta</th>
    <th>Definicion</th>
  </tr>
  <tr>
    <td>POST /users/login</td>
    <td>Iniciar sesion de un usuario</td>
  </tr>
  <tr>
    <td>POST /users/register</td>
    <td>Registrar usuario</td>
  </tr>
  <tr>
    <td>POST /content</td>
    <td>Crear un contenido</td>
  </tr>
  <tr>
    <td>POST /users/providers/{provider_id}/service</td>
    <td>Crear un servicio de un proveedor</td>
  </tr>
  <tr>
    <td>POST /users/clients/{client_id}/content</td>
    <td>Crear un contenido de un cliente</td>
  </tr>
</table>
<h3>PUT</h3>
<table>
  <tr>
    <th>Ruta</th>
    <th>Definicion</th>
  </tr>
  <tr>
    <td>PUT /users/clients/{client_id}/cart</td>
    <td>Modificar el carro de un cliente</td>
  </tr>
  <tr>
    <td>PUT /users/clients/{client_id}</td>
    <td>Modificar cliente</td>
  </tr>
  <tr>
    <td>PUT /users/providers/{provider_id}/services/{service_id}</td>
    <td>Modificar proveedor</td>
  </tr>
  <tr>
    <td>PUT /users/providers/{provider_id}/content/{content_id}</td>
    <td>Modificar contenido de un proveedor</td>
  </tr>
  <tr>
    <td>PUT /users/clients/{client_id}/content/{content_id}</td>
    <td>Modificar contenido de un cliente</td>
  </tr>
</table>
<h3>DELETE</h3>
<table>
  <tr>
    <th>Ruta</th>
    <th>Definicion</th>
  </tr>
  <tr>
    <td>DELETE /users/providers/{provider_id}/services/{service_id}</td>
    <td>Eliminar un servicio por id</td>
  </tr>
  <tr>
    <td>DELETE /users/providers/{provider_id}/content/{content_id}</td>
    <td>Eliminar un contenido de un proveedor</td>
  </tr>
  <tr>
    <td>DELETE /users/clients/{client_id}/content/{content_id}</td>
    <td>Eliminar un contenido de un cliente</td>
  </tr>
</table>