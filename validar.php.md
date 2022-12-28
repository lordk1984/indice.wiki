<?php


if(isset($_POST['submit'])) {
    
   if(empty($tipo)){
    echo "<p class='error'>* agrega un tipo de contrato</p>";
    
} 
   
    
if(empty($primerapellido)){
    echo "<p class='error'>* agrega un campo en el primer apellido</p>";
  
}
if(empty($fojas)){
    echo "<p class='error'>* agrega una foja</p>";
  
}
if(empty($numero)){
    echo "<p class='error'>* agrega un numero</p>";
  
}
if(empty($año)){
    
   echo "<p class='error'>* agrega el año</p>";  
}else{
    
      if(is_numeric($año )){
            echo "<p class='error'>* el año debe ser un numero</p>"; 
      }
}


}