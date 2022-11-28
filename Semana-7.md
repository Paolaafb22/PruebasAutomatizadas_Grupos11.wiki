## MISW4103-Pruebas-automatizadas-de-software: Grupos11

### Integrantes:

| Nombre                        | Correo                                                            |
| ----------------------------- | ----------------------------------------------------------------- |
|Leonardo Wilches               |l.wilchesm@uniandes.edu.co                                         |
| Paola Andrea Forero           | p.forerob@uniandes.edu.co                                         |
| Mario Gomez                   | mr.gomezc1@uniandes.edu.co                                        |
|Rafael Humberto Rodriguez      |rh.rodriguezr1@uniandes.edu.co                                     |
|Manuel Francisco Vallejo       |mf.vallejo@uniandes.edu.co                                         |

## GENERACION DE DATOS:

## Instruccion para Ejecución de Test Escenarios:
 
   1. Readme.txt ejecucion test cypress:
   
      [Readme_cypress](https://github.com/Paolaafb22/PruebasAutomatizadas_Grupos11/blob/main/cypress/Readme_cypress.txt)
      
   
   2. Readmet.txt ejecucion test playwrigth: 
     
      [Readme_playwrigth](https://github.com/Paolaafb22/PruebasAutomatizadas_Grupos11/blob/main/playwright/Readme_playwright.md)


      

## Funcionalidades:

| Identificador | Funcionalidad | Descripción |
|-|-|-|
| F000 | Creación de Posts |  Permite crear un espacio en el cual el usuario personaliza el contenido agregando texto, imágenes y videos   para su publicación.|
| F001 | Login succes to GHOST |  Permite login a modulo administrador de app Ghost  y acceder a todas las funcionalidades.|
| F002 | List Tags  GHOST  |  A través de esta opción un user con privilegios de edición y configuración en la plataforma en interfaz principal menu lateral sección TAGS puede listar las Categorias Representadas como TAGS.|
| F003 | Create Tag succes  GHOST |  A través de esta opción del menú principal lateral sección TAGS un user con privelegios puede crear una nueva categoría (TAG) y posteriormente asignar POST a esta categoría. Esta funcionalidad permite tener una clasificación y ordenamiento de nuestros post en el BLOG.|
| F004 | Edit GHOST TAG | A través de esta opcin un user con privilegios de edición y configuración en la plataforma en interfaz principal menú lateral sección TAGS puede escoger una categoria TAG de acuerdo a su necesidad y modificar el nombre.|
| F005 |Borrar Tag GHOST |  A través de esta opción un user con privilegios de edición y configuración en la plataforma en interfaz principal menú lateral sección TAGS puede eleminar una categoria TAG de acuerdo a su necesidad.|
| F006 | Creación de cuenta | Al abrir la aplicación Ghost (localmente) por primera vez, el usuario es redirigido a una vista de creación de cuenta. Esta cuenta solicita ingresar cuatro campos nombre del nuevo sitio, nombre del usuario, correo de usuario, y contraseña clic en el botón para crear la cuenta.|
| F007 | Creación de Posts | Permite escribir artículos para su publicación el contenito puede incluir texto, imágenes, y videos.|
| F008 | Configuración de Posts | Cuando se crea un post permite configurar los siguientes campos la URL del post, los tags asociados al post, la fecha de publicación, las personas que pueden acceder al post, los autores, los metadatos del post, y la publicación en redes sociales.|
| F009 | Publicación de Posts | Despues de crear/modificar el post se puede publicar a su terminación o agendar para publicar posterioremente.|
| F010 | previsualizar Posts| Permite tener un primer vistazo antes de publicar el post.|
| F011 | Settings General|publicación básica y metadatos de sitios de detalles |
| F012 | Settings Designs|Personalizar el sitio y administrar los temas|
| F013 | Settings Members|Opciones de acceso, suscripción y precios |
| F014 | Settings Integration|Hacer que Ghost funcione con aplicaciones y herramientas|
| F015 | Settings Email Newsletter|Personalizar correos electronicos y establecer direcciones de correo electronico|
| F016 | Creación member |  Permite crear un usuario para la aplicacion.|
| F017 | Borrar member |  A través de esta opción un user con privilegios de edición y configuración en la plataforma en interfaz principal menú lateral sección members puede eliminar un member de acuerdo a su necesidad.|
| F018 | Editar member |  A través de esta opción un user con privilegios de edición y configuración en la plataforma en interfaz principal menú lateral sección members puede editar un member de acuerdo a su necesidad.|
| F019 | Exportar members |  A través de esta opción un user con privilegios de edición y configuración en la plataforma en interfaz principal menú lateral sección members puede exportar los members de acuerdo a su necesidad.|
| F020 | Crear page | El usuario administrador puede usar la funcionalidad crear page en esta se puede configurar Tag, adicionar texto, imagenes y videos.|
| F021 | Previsualizar page | El usuario administrador puede usar la funcionalidad crear page y antes de ser publicado tiene la funcionalidad de visualizar el contenido antes de ser publicado.|
| F021 | Configurar page | El usuario administrador puede usar la funcionalidad crear page y configurar información de acuerdo a sus necesidades como cambiar a URL page, seleccionar tags , la fecha de publicación, las personas que pueden acceder al contenido, los autores, los metadatos|
| F022 | Eliminar page | el usuario administrador puede eliminar un page existente antes de eliminar se muestra mensaje de confirmación.|
| F023 | Despublicar page | El usuario administrador despues de publicar un page tiene la fucionalidad de despublicar el page para no ser visualizado.|





## Listado de escenarios

|No|funcionalidad|Escenario   ID|Escenario description|Resultado|Generacion de Datos|Api Automatizacion|Tester|
|-|-|-|-|-|-|-|-|
|1|Crear tag|E001|Crear tag con nombre, datos válidos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|2|Crear tag|E002|Crear tag con  nombre   igual a frontera 191 caracteres|POSITIVO|Aletaorio-faker|cypress|Mario Gomez|
|3|Crear tag|E003|Crear tag con  nombre   igual a 1 carácter|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|4|Crear tag|E004|Crear tag con  nombre   mayor a frontera 191 caracteres|NEGATIVO|Pseudo-Aleatorio|cypress|Mario Gomez|
|5|Crear tag|E005|Crear tag con nombre Vacios|NEGATIVO|a priori -mockaroo|cypress|Mario Gomez|
|6|Crear tag|E006|Crear tag con nombre datos no validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|7|Crear tag|E007|Crear tag con nombre y descripcion, datos válidos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|8|Crear tag|E008|Crear tag    Descripcion   igual a frontera 500 caracteres|POSITIVO|Aletaorio-faker|cypress|Mario Gomez|
|9|Crear tag|E009|Crear tag con  descripcion   igual a 1 carácter|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|10|Crear tag|E010|Crear tag con descripcion   mayor a frontera 500 caracteres|NEGATIVO|Pseudo-Aleatorio|cypress|Mario Gomez|
|11|Crear tag|E011|Crear tag con description datos no validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|12|Crear tag|E012|Crear tag , Meta-Title con datos validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|13|Crear tag|E013|Crear tag Meta-title   igual a frontera 191  caracteres|POSITIVO|Aletaorio-faker|cypress|Mario Gomez|
|14|Crear tag|E014|Crear tag con   Meta-title   igual a 1 carácter|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|15|Crear tag|E015|Crear tag con   Meta-title mayor a frontera 300 caracteres|NEGATIVO|Pseudo-Aleatorio|cypress|Mario Gomez|
|16|Crear tag|E016|Crear tag con Meta-title datos no validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|17|Crear tag|E017|Crear tag con Meta descripcion, datos válidos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|18|Crear tag|E018|Crear tag   con Meta Descripcion   igual a frontera 500 caracteres|POSITIVO|Aletaorio-faker|cypress|Mario Gomez|
|19|Crear tag|E019|Crear tag con  Meta descripcion   igual a 1 carácter|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|20|Crear tag|E020|Crear tag con Meta descripcion   mayor a frontera 500 caracteres|NEGATIVO|Pseudo-Aleatorio|cypress|Mario Gomez|
|21|Crear tag|E021|Crear tag con Meta description datos no validos|NEGATIVO|a priori -mockaroo|cypress|Mario Gomez|
|22|Crear tag|E022|Crear tag con Meta Canonical URL, datos válidos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|23|Crear tag|E023|Crear tag con Meta  Canonical URL datos no validos|NEGATIVO|a priori -mockaroo|cypress|Mario Gomez|
|24|Crear tag|E024|Crear tag , twitter-Title con datos validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|25|Crear tag|E025|Crear tag twitter-title   igual a frontera 191  caracteres|POSITIVO|Aletaorio-faker|cypress|Mario Gomez|
|26|Crear tag|E026|Crear tag con   twitter-title   igual a 1 carácter|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|27|Crear tag|E027|Crear tag con   twitter-title mayor a frontera 300 caracteres|NEGATIVO|Pseudo-Aleatorio|cypress|Mario Gomez|
|28|Crear tag|E028|Crear tag con twitter-title datos no validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|29|Crear tag|E029|Crear tag , twitter-description con datos validos|POSITIVO|a priori -mockaroo|cypress|Mario Gomez|
|30|Crear tag|E030|Crear tag twitter-Description   igual a frontera 500 caracteres|POSITIVO|Aletaorio-faker|cypress|Mario Gomez|
|31|Change Settings|EC01|Settings general Title & Description|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|32|Change Settings|EC02|Settings general Title Publication Language|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|33|Change Settings|EC03|Settings Meta Data  Meta Title|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|34|Change Settings|EC04|Settings Meta Data  Meta Title|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|35|Change Settings|EC05|Settings Meta Description|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|36|Change Settings|EC06|Settings Meta Description|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|37|Change Settings|EC07|Settings Twitter Card Twitter Tittle|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|38|Change Settings|EC08|Settings Twitter Card Twitter Tittle|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|39|Change Settings|EC09|Settings Twitter Description|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|40|Change Settings|EC10|Settings Twitter Description|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|41|Change Settings|EC11|Setting General Facebook card Facebook Title|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|42|Change Settings|EC12|Setting General Facebook card Facebook Title|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|43|Change Settings|EC13|Setting General Facebook card Facebook Description|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|44|Change Settings|EC14|Setting General Facebook card Facebook Description|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|45|Change Settings|EC15|Setting General Facebook card Social accounts facebook|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|46|Change Settings|EC16|Setting General Facebook card Social accounts facebook|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|47|Change Settings|EC17|Setting General Facebook card Social accounts twitter|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|48|Change Settings|EC18|Setting General Facebook card Social accounts twitter|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|49|Change Settings|EC19|Settings Membership portal settings Look and feel Signup|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|50|Change Settings|EC20|Settings Membership portal settings Suport email address|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|51|Change Settings|EC21|Settings Membership portal settings Suport email address|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|52|Change Settings|EC22|Settings Emailnewsletter customize name|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|53|Change Settings|EC23|Settings Emailnewsletter customize name|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|54|Change Settings|EC24|Settings Emailnewsletter customize description|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|55|Change Settings|EC25|Settings Emailnewsletter customize description|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|56|Change Settings|EC26|Settings Emailnewsletter customize sender name|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|57|Change Settings|EC27|Settings Emailnewsletter customize sender name|NEGATIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|58|Change Settings|EC28|Settings Emailnewsletter customize Email Address|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|59|Change Settings|EC29|Settings Navigation Home|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|60|Change Settings|EC30|Settings Navigation About|POSITIVO|Aletaorio-faker|Playwright|Rafael Rodriguez|
|61|Create Account|EC31|account_1_create_mail_not_valid   |NEGATIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|62|Create Account|EC32| account_2_create_password_not_valid|NEGATIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|63|Create Account|EC33| account_3_create_password_sucessful_valid|POSITIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|64|Create Post|EC34| post_1_create_post_without_description_success|POSITIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|65|Create Post|EC35| post_2_create_post_with_image_success|POSITIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|66|Create Post|EC36| post_3_create_post_basic_success|POSITIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|67|Create Post|EC37| post_4_delete_post|POSITIVO|a priori -mockaroo|Playwright|Leonardo Wilches|
|68|Create Page|E001|Crea page con titulo y descripción|POSITIVO|Aletaorio-faker|cypress|Paola Forero|
|69|Create Page|E002|Crea page y asigna Tag|POSITIVO|Aletaorio-faker|cypress|Paola Forero|
|70|Create Page|E003|Crea  y publica page|POSITIVO|Aletaorio-faker|cypress|Paola Forero|
|71|Create Page|E004|Crea y despublica page|POSITIVO|Aletaorio-faker|cypress|Paola Forero|
|72|Visualizar Page|E005|Visualiza page publicada|POSITIVO|Aletaorio-faker|cypress|Paola Forero|
|73|Create Page|E006|Crea page y asigna Tag carácter invalido|NEGATIVO|Aletaorio-faker|cypress|Paola Forero|
|74|Create Page|E007|Crea page y agrega Excerpt mayor al limite|NEGATIVO|Aletaorio-faker|cypress|Paola Forero|
|75|Create Page|E008|Crea page y titulo mayor al limite|NEGATIVO|Aletaorio-faker|cypress|Paola Forero|
|76|Create Page|E009|Crea page y TAG mayor al limite|NEGATIVO|Aletaorio-faker|cypress|Paola Forero|
|77|Publicar Page|E010|Publica page con titulo vacio|NEGATIVO|Aletaorio-faker|cypress|Paola Forero|
