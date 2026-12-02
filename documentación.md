# Comprobación de hashes (MD5)

Hashes que nos han dado:

![[Pasted image 20261202084244.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202084244.png)

Hashes comprobados:

![[Pasted image 20261202084632.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202084632.png)

![[Pasted image 20261202084717.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202084717.png)

Tras comprobar los hashes, podemos observar que dan lo mismo tanto en la evidencia de la adquisición como en nuestro ordenador, viendo así que esta correcto.

# Análisis forense del sistema

## 1. Describe el entorno de trabajo que has elegido para realizar la actividad.

El entorno donde se ha realizado el trabajo es la máquina virtual de Windows 11 Home Free dentro de Oracle VirtualBox V.7.2.20.

Herramientas que hemos usado:
- FTK Imager V.8.3.0.27
- Autopsy V.4.23.1
- Windows Registry Recovery V.3.1.3.0
- DCode V5.7
- Registry Explorer V.2026.10.2

# 3.Describe el sistema operativo instalado y documenta, como mínimo:
## 1. Tamaño de la partición que vas a analizar.
La evidencia que he analizado es la imagen forense **AFI_W.E01**, que contiene una única partición con sistema de ficheros **NTFS** (la que FTK Imager muestra como _NONAME NTFS_).

Según las propiedades del sistema de ficheros que ofrece FTK Imager, la partición tiene un tamaño de clúster de **4.096 bytes** y un total de **640.583 clústeres**. Con estos datos, el tamaño se calcula así:

640.583 clústeres × 4.096 bytes = **2.623.827.968 bytes**, lo que equivale a unos **2,44 GiB** (aproximadamente 2,62 GB).

De ese total, **282.524 clústeres** figuran como libres (unos 1,08 GiB), por lo que el espacio ocupado ronda los 1,36 GiB.

![](img/tamaño.png)


## 2. Sistema operativo y versión.
Para saber qué sistema operativo hay instalado, exporté la colmena `SOFTWARE` desde FTK Imager y la abrí con un visor de registro. Después fui a la clave `SOFTWARE\Microsoft\Windows NT\CurrentVersion`, que es donde Windows guarda los datos de su propia instalación.

Los valores que aparecen son estos:

- **ProductName:** Microsoft Windows XP
- **CurrentVersion:** 5.1
- **CurrentBuildNumber:** 2600

Con esto queda claro que el sistema operativo de la evidencia es **Microsoft Windows XP**, versión 5.1, compilación 2600.
![](img/sistema_operativo.png)


## 3. Nombre del usuario y organización registrados
Los valores que aparecen son:

- **RegisteredOwner:** John
- **RegisteredOrganization:** home

Es decir, el sistema está registrado a nombre del usuario **John** y de la organización **home**. Hay que tener en cuenta que son datos que se escriben a mano durante la instalación, así que no prueban por sí solos quién usaba realmente el equipo.

![](img/nombre_usuario.png)

## 4. **Product ID asociado al sistema**
El valor que aparece en **ProductId** es:

- **ProductId:** 76487-341-1072684-22504

![](img/id.png)

## 5. **Service Pack instalado**

El valor que aparece en **CSDVersion** es:

- **CSDVersion:** Service Pack 3

Esto significa que el equipo tiene instalado el **Service Pack 3 de Windows XP**, que es el último que Microsoft publicó para este sistema. Además, el valor **BuildLab** (`2600.xpsp.080413-2111`) encaja con esa versión, ya que corresponde a una compilación de XP con SP3.

![](img/service_pack.png)


## 6. Fecha y hora de instalación del sistema operativo
**Fecha y hora de instalación del sistema operativo**

El valor que aparece en **InstallDate** es:

- **InstallDate:** `0x51700e6e` (1.366.298.222 en decimal)

Es un valor de tipo REG_DWORD que guarda la fecha en formato Unix, al convertirlo, la instalación del sistema operativo se hizo el **18 de abril de 2013 a las 15:17:02 (UTC)**.

Como observación, la clave `CurrentVersion` tiene como fecha de modificación el 28/03/2013, que es anterior a la fecha de instalación obtenida. 

![](img/fecha_hora.png)

## 7. Fecha y hora del último apagado (_shutdown_).

- **Windows Filetime (UTC):** 2013-06-19 02:11:46
- **Windows Filetime (hora de España):** 2013-06-19 04:11:46 +02:00

Es decir, el último apagado del sistema se produjo el **19 de junio de 2013 a las 02:11:46 (UTC)**, que son las **04:11:46 en hora de verano de España (CEST)**.

![](img/fecha_hora_ultima.png)
---

# 3. Determina qué usuarios están definidos en el sistema, sin contar las cuentas predeterminadas.
## `john`
- Logon:      28/03/2013 3:10:49  --> Antes de la instalación del sistema operativo
- Contraseña: 18/04/2013 15:18:44

![img](img/john_user.png)

## `Ian`
- Logon:      25/04/2013 2:06:52
- Contraseña: 18/04/2013 15:18:44

![img](img/ian_user.png)

## `jessy`
- Logon:      23/04/2013 56:18:56
- Contraseña: 18/04/2013 15:18:44

![img](img/jessy_user.png)

>[!warning]
>La fecha del último inicio de sesión del usuario `john` es anterior a su último cambio de contraseña. Además, el último inicio de sesión del usuario `john` es previo a la supuesta instalación del sistema operativo.

# Línea de tiempo

![linea de tiempo](img/linea_tiempo.jpg)

---

# 4. Localiza y analiza los siguientes hallazgos:
## 1. Archivos eliminados y su recuperación, cuando sea posible:

Se han encontrado en el dispositivo 506 archivos eliminados, dentro de estos hemos hallado 20 imágenes eliminadas con contenido relacionado a las drogas. La ubicación de estos archivos es ``/img_AFI_W.E01/$OrphanFiles/mercancia.jpg``. Esta es una imagen general:
![](img/vista_general.png)

Dentro de ellas, podemos encontrar indicios de aprendizaje en creación de drogas a través de las siguientes imagenes:

![](img/hoja_deriv.png)
![](img/creacion_c.png)

También encontramos imágenes mostrando almacenes clandestinos de droga, situados en diferentes lugares, uno llamado terrassa y otro mataro.

![](img/almacén.png)
![](img/almacen_t.png)

## 2. Documentos y fotografías relacionados con las presuntas conductas delictivas.
Se han encontrado un total de 24 imágenes, de las cuales 20 fueron halladas tras recuperarlas como se ha mencionado en el apartado anterior. Además se han encontrado 4 imágenes dentro de la ubicación ``/img_AFI_W.E01/Documents and Settings/John/My Documents/mataro store``
![](img/documento_john.png)

las imágenes muestran la posible localización de un almacén de compra-venta de droga: \
![](img/img.png)

También, se ha encontrado un archivo .pdf llamado "coca", donde se puede leer varia información sobre la misma.
![](img/doc_1.png)

## 3. Metadatos de las fotografías: ¿existen?, ¿qué información permiten obtener?

Todas las imágenes eliminadas relacionadas con contenido de estupefacientes pertenecen al usuario `john` (identificado por su RID).

![img](img/metadatos_imagenes.png)

## 4. Hojas de cálculo:
1. contrasenyas.xls: 
	- Ruta completa de localización del archivo: /img_AFI_W.E01/Documents and Settings/John/My Documents/contrasenyas.xls
    
		- Contenido del fichero: 
		
		  ![[Pasted image 20261202091406.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202091406.png)
      
		- Marcas de tiempo MAC: 
    
		  Modified --> 2013-04-23 01:34:22 CEST
      
		  Accessed --> 2013-04-23 02:57:53 CEST
      
		  Created --> 2013-04-23 02:57:53 CEST
      
		  Changed --> 2013-04-23 02:57:53 CEST
      
		- Tamaño lógico del fichero --> 24064
    
		- Hashes del fichero:
    
		  MD5 --> 0A76CD274E4F4750B69CC57A4AA9A5B0
      
		  SHA-256 --> 6B3141CDC7414ABEFB54958A111D357EF4E4FAC4A67DC739EDA45E9C40E7A7AC
      
	2. Dc1.xls:
		- Ruta completa de localización del archivo: /img_AFI_W.E01/RECYCLER/S-1-5-21-1343024091-152049171-725345543-1004/Dc1.xls
    
		- Contenido del fichero:
	  ![[Pasted image 20261202093725.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093725.png)
      ![[Pasted image 20261202093745.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093745.png)
      ![[Pasted image 20261202093801.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093801.png)
      ![[Pasted image 20261202093821.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093821.png)
      ![[Pasted image 20261202093833.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093833.png)
      ![[Pasted image 20261202093049.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093049.png)
      
		- Marcas de tiempo MAC:
    
		  Modified --> 2013-03-01 02:48:58 CET
      
		  Accessed --> 2013-03-28 04:09:51 CET
      
		  Created --> 2013-04-23 04:12:47 CEST
      
		  Changed --> 2013-03-28 04:09:54 CET
      
		- Tamaño lógico del fichero: 323584
    
		- Hashes del fichero:
    
		  MD5 --> 8BF95BC38E190D29924815187BF67F88
      
		  SHA-256 --> 48BEAA0F327B48198204B938001A8C4F3C5DD952F3A9B170BB064E2BC41FF6ED
      
## 5. Ficheros comprimidos:
1. npdrmv2.zip:
    - Ruta completa de localización del archivo: /img_AFI_W.E01/Program Files/Windows Media Player/npdrmv2.zip
    
		- Contenido del fichero:
		
		  ![[Pasted image 20261202102432.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202102432.png)
      
		- Marcas de tiempo MAC:
    
		  Modified --> 2008-04-14 14:00:00 CEST
      
		  Accessed --> 2013-04-18 17:13:28 CEST
      
		  Created --> 2013-04-18 17:13:28 CEST
      
		  Changed --> 2013-04-18 17:13:28 CEST
      
		- Tamaño lógico del fichero: 403
    
		- Hashes del fichero:
    
		  MD5 --> D0AB9975792977E620A5E42B3B88A4F1
      
		  SHA-256 --> C9A239CE11C30CA41FF3CC9EC6E88A757CC6B3D94F94CD7585F962D372515517
      
	2. npds.zip:
    - Ruta completa de localización del archivo: /img_AFI_W.E01/Program Files/Windows Media Player/npds.zip
    
		- Contenido del fichero:
		
		  ![[Pasted image 20261202103045.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202093745.png)
      
		- Marcas de tiempo MAC:
    
		  Modified --> 2008-04-14 14:00:00 CEST
      
		  Accessed --> 2013-04-18 17:13:28 CEST
      
		  Created --> 2013-04-18 17:13:28 CEST
      
		  Changed --> 2013-04-18 17:13:28 CEST
      
		- Tamaño lógico del fichero: 22060
    
		- Hashes del fichero:
    
		  MD5 --> C1A05574369B552F87898FDC6124AA74
      
		  SHA-256 --> 1E7791758CCC9A14C4A4E60514D97A8DDFE522EDCDE0CFBBED0388CDB70AD923
      
	3. Ficheros .cab:
		- Son ficheros encontrados dentro del ordenador sin relevancia, ya que corresponden a archivos del sistema y no a contenido de los usuarios.
		  ![[Pasted image 20261202104643.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202104643.png)
		  
## 6. Ficheros protegidos con contraseña:
1. pedofilia.zip:
		- Ruta completa de localización del archivo: /img_AFI_W.E01/Documents and Settings/Ian/My Documents/My pictures/pedofilia.zip
    
	- Contenido del fichero:
		
		![[Pasted image 20261202104928.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202104928.png)
    
		- Marcas de tiempo MAC:
    
		  Modified --> 2013-03-28 05:33:36 CET
      
		  Accessed --> 2013-04-23 04:08:37 CEST
      
		  Created --> 2013-04-23 04:08:36 CEST
      
		  Changed --> 2013-04-23 04:08:37 CEST
      
		- Tamaño lógico del fichero: 8899826
    
		- Hashes del fichero:
    
		  MD5 --> A54529C01BF3A24963DED1FA74579DE5
      
		  SHA-256 --> 34CE197333D7BD4B5B971039C16ADFE36F252880E0C4124BCAD4B2F8E119149D
      
		>[!important] Nota: el fichero está encriptado con contraseña dentro de Autopsy, al descargarlo deja acceder a su contenido sin necesidad de contraseña, pudiendo así ver su contenido. 
		>Lo que sí queda encriptado con la contraseña son las imágenes, quedando inaccesibles para las personas que no tengan la contraseña.

## 7. Actividad de navegación por Internet: historial, direcciones favoritas, búsquedas y otros rastros disponibles:
### Cookies:
Dentro de las cookies hallamos algunas paginas importantes para el caso.
![](img/cookies_john.png) \
En esta imagen se puede observar la url de la pagina asociada a las cookies siendo esta "mataro-parc.com", pagina asociada al presunto almacén de compra-venta de drogas.

![](img/cookies_john2.png) \
En esta otra imagen observamos, la pagina web "narcoticweb", donde el usuario ha podido informarse sobre temas de narcóticos. 

### Marcadores:
Conforme al apartado de los marcadores registrados en el usuario "john" destacan los siguientes:

![](img/fav_john_.png) \
Podemos ver búsqueda de licencias para el presunto uso de drogas o compra-venta de las mismas.

![](img/fav_john_1.png) \
National drugs observatory se denomina a la documentación sobre el uso y abuso de drogas entre otros.

![](img/fav_john_2.png)

### Historial:
Dentro del historial de búsquedas encontramos hallazgos sobre las paginas visitadas por el usuario john.

Como ya vimos en las cookies del navegador, coincide con el uso de las mismas webs dentro del historial:
![](img/history_john_1.png)
 
![](img/history_john_2.png)

Además, hallamos en el usuario Ian busquedas sobre otra posible conducta delictiva, que luego hablaremos en profundidad. \
![](img/history_ian.png)

### Busquedas:
Dentro de las búsquedas realizadas por el usuario john, encontramos reticentemente búsquedas sobre los almacenes de compra-venta de droga y sobre información de las mismas. \
![](img/prueba_droga_search.png) 

Ejemplo más a fondo: \
![](img/search_john.png)

Continuando con los hallazgos sobre la posible conducta delictiva del usuario ian, hemos encontrado lo siguiente: 
En la siguiente imagen, vemos a grandes rasgos parte del historial de búsquedas realizado por ian. 
![](img/prueba_pedo_search.png) \
Las mismas no aparecen en el historial, por lo que podría significar que fueron eliminados pero aun se conserva su historial de búsqueda. 

Ejemplo más a fondo: \
![](img/search_ian.png)

# 5. ¿Has localizado hallazgos relacionados con otro posible tipo de conducta delictiva? Si es así, descríbelos, documenta su localización e indica qué actuaciones plantearías en el supuesto del caso. Puedes usar como guía los apartados de la pregunta 4.

Tras una exhaustiva investigación dentro de la imagen proporcionada, hemos descubierto que hay otro hallazgo dentro del perfil de Ian llamado pedofilia.zip.

Tras intentar acceder a los archivos, nos encontramos con que sí podemos extraer la carpeta del .zip pero no podemos ver las imágenes debido a que están encriptadas con contraseña. Al no tener la contraseña, no podemos visualizar las imágenes y tampoco ver si de verdad se trata de pedofilia o no.

1. pedofilia.zip:
	  - Ruta completa de localización del archivo: /img_AFI_W.E01/Documents and Settings/Ian/My Documents/My pictures/pedofilia.zip
    
		- Contenido del fichero:
		
		![[Pasted image 20261202104928.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202104928.png)
    
		- Marcas de tiempo MAC:
    
		  Modified --> 2013-03-28 05:33:36 CET
      
		  Accessed --> 2013-04-23 04:08:37 CEST
      
		  Created --> 2013-04-23 04:08:36 CEST
      
		  Changed --> 2013-04-23 04:08:37 CEST
      
		- Tamaño lógico del fichero: 8899826
    
		- Hashes del fichero:
    
		  MD5 --> A54529C01BF3A24963DED1FA74579DE5
      
		  SHA-256 --> 34CE197333D7BD4B5B971039C16ADFE36F252880E0C4124BCAD4B2F8E119149D
		
>[!important] Nota: el fichero está encriptado con contraseña dentro de Autopsy, al descargarlo deja acceder a su contenido sin necesidad de contraseña, pudiendo así ver su contenido. Lo que sí queda encriptado con la contraseña son las imágenes, quedando inaccesibles para las personas que no tengan la contraseña.
