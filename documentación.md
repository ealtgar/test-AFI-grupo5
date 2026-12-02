# Comprobación de hashes (MD5)

Hashes que nos han dado:

![[Pasted image 20261202084244.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202084244.png)

Hashes comprobados:

![[Pasted image 20261202084632.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202084632.png)

![[Pasted image 20261202084717.png]](https://github.com/ealtgar/test-AFI-grupo5/blob/main/img/Pasted%20image%2020261202084717.png)

Tras comprobar los hashes, podemos observar que dan lo mismo tanto en la evidencia de la adquisición como en nuestro ordenador, viendo así que esta correcto.

# Análisis forense del sistema

### 1. Describe el entorno de trabajo que has elegido para realizar la actividad.

El entorno donde se ha realizado el trabajo es la máquina virtual de Windows 11 Home Free dentro de Oracle VirtualBox V.7.2.20.

Herramientas que hemos usado:
- FTK Imager V.8.3.0.27
- Autopsy V.4.23.1
- Windows Registry Recovery V.3.1.3.0
- DCode V5.7
- Registry Explorer V.2026.10.2

# 4. Localiza y analiza los siguientes hallazgos:
## 1. Archivos eliminados y su recuperación, cuando sea posible:

Se han encontrado en el dispositivo 506 archivos eliminados, dentro de estos podemos encontrar imágenes eliminadas sobre drogas. Esta es una imagen general:
![](img/vista_general.png)

Dentro de ellas, podemos encontrar indicios de aprendizaje en creación de drogas a través de las siguientes imagenes:

![](img/hoja_deriv.png)
![](img/creacion_c.png)

También encontramos imágenes mostrando almacenes clandestinos de droga, situados en diferentes lugares, uno llamado terrassa y otro mataro.

![](img/almacén.png)
![](img/almacen_t.png)

## 2. Documentos y fotografías relacionados con las presuntas conductas delictivas.

## 3. Metadatos de las fotografías: ¿existen?, ¿qué información permiten obtener?

## 4. Localiza y analiza los siguientes hallazgos. Relaciónalos, cuando sea posible, con la cuenta de usuario a la que pertenecen:

4. Hojas de cálculo:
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
      
5. Ficheros comprimidos:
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
		  
6. Ficheros protegidos con contraseña:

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

## 5. ¿Has localizado hallazgos relacionados con otro posible tipo de conducta delictiva? Si es así, descríbelos, documenta su localización e indica qué actuaciones plantearías en el supuesto del caso. Puedes usar como guía los apartados de la pregunta 4.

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
