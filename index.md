
<!DOCTYPE html>
<!--
Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
Click nbfs://nbhost/SystemFileSystem/Templates/Project/PHP/PHPProject.php to edit this template
-->
<html>
    <head>
        <meta charset="UTF-8">
        <title>Sistema de Indices Conservador Bienes Raices Concepción </title>
        
        <meta charset="utf8">
        
    </head>
    <body>
        <title >Ingreso de Indices</title>
         <link rel="Stylesheet" href="estilo.css">
        <form action="procesar.php" method="post">
            
            Primer Apellido: <input type="text" name="primerapellido"/>
            Segundo Apellido: <input type="text" name="segundoapellido"/>
            Primer Nombre: <input type="text" name="nombre"/>
            Segundo Nombre: <input type="text" name="segundonombre"/>
              fojas: <input type="text" name="fojas"/>
              Numero: <input type="text" name="numero"/>
              Año: <input type="text" name="año"/>
              Tipo de contrato: <input type="text" name="tipo"/>
              Dirección: <input type="text" name="direccion"/>
              Rol: <input type="text" type="text" name="rol"/> 
              Vendedor: <input type="text" name="vendedor"/>
             
              <input type="submit" name="Guardar"/>

                           <?php
              include("validar.php");
             ?>
        </form>
        
        
    </body>
</html>