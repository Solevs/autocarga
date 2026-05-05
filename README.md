# 🧪 Laboratorio – Implementación de Carga Automática con Composer (PSR-4)

![PHP](https://img.shields.io/badge/PHP-8.x-blue)
![Composer](https://img.shields.io/badge/Composer-2.x-orange)
![PSR-4](https://img.shields.io/badge/Standard-PSR--4-green)
![VSCode](https://img.shields.io/badge/Editor-VSCode-blue)
![Estado](https://img.shields.io/badge/Estado-Completado-success)

---

## 📑 Tabla de Contenido

1. [Prerrequisitos](#1-prerrequisitos-ecosistema-de-desarrollo)  
2. [Flujo de Comandos](#2-flujo-de-comandos-utilizados)  
3. [Transición de Carga Manual a Autoload](#3-transición-de-carga-manual-a-autoload-psr-4)  
4. [Configuración del Autoload](#4-configuración-del-autoload-psr-4)  
5. [Estructura del Proyecto](#5-estructura-del-proyecto)  
6. [Implementación de Clases](#6-implementación-de-clases)  
7. [Archivo de Prueba](#7-archivo-de-prueba)  
8. [Ejecución](#8-ejecución-del-proyecto)  
9. [Resultados](#9-resultados-obtenidos)  
10. [Capturas del Laboratorio](#capturas-del-laboratorio)  
11. [Arquitectura](#10-arquitectura-del-sistema)  
12. [Dificultades](#11-dificultades-y-soluciones)  
13. [Gitignore](#12-gitignore-y-buenas-prácticas)  
14. [Conclusiones](#13-conclusiones)  
15. [Referencias](#14-referencias)  
16. [Fecha](#-fecha-de-ejecución-del-laboratorio)  
17. [Información del Estudiante](#-información-del-estudiante-footer)  

---

## 1. Prerrequisitos (Ecosistema de desarrollo)

- 🪟 Sistema Operativo: Windows 11  
- 🐘 PHP: 8.x  
- 📦 Composer: 2.x  
- 💻 Visual Studio Code  
- 🛠️ WampServer  

---

## 2. Flujo de Comandos Utilizados

```bash
# 1. Instalar dependencias
composer install

# 2. Configurar composer.json (PSR-4)

# 3. Generar autoload
composer dump-autoload

# 4. Ejecutar programa
php prueba.php
```

---

## 3. Transición de Carga Manual a Autoload (PSR-4)

### 🔹 Método Inicial (Manual)

```php
require 'App/User.php';
require 'Database/Model/ProductModel.php';
```

❌ Problemas:
- Código repetitivo  
- Difícil mantenimiento  
- No escalable  

---

### 🔹 Método Final (Composer)

```php
require 'vendor/autoload.php';

use App\User;
use Database\Model\ProductModel;
```

✔️ Ventajas:
- Carga automática  
- Código limpio  
- Escalable  

---

## 4. Configuración del Autoload (PSR-4)

```json
{
  "autoload": {
    "psr-4": {
      "App\\": "App/",
      "Database\\": "Database/"
    }
  }
}
```

---

## 5. Estructura del Proyecto

```
App/
 └── User.php

Database/
 └── Model/
     └── ProductModel.php

vendor/
prueba.php
composer.json
```

---

## 6. Implementación de Clases

### User.php

```php
namespace App;

class User {
    public function getName() {
        return "Dave";
    }
}
```

---

### ProductModel.php

```php
namespace Database\Model;

class ProductModel {
    public function getId() {
        return 123;
    }
}
```

---

## 7. Archivo de Prueba

```php
<?php

require 'vendor/autoload.php';

use App\User;
use Database\Model\ProductModel;

$user = new User();
echo $user->getName();

echo "\n";

$product = new ProductModel();
echo $product->getId();
```

---

## 8. Ejecución del Proyecto

```bash
php prueba.php
```

---

## 9. Resultados Obtenidos

```
Dave
123
```

✔️ Autoload funcionando correctamente  
✔️ Sin errores  

---

## 10. 📸 Capturas del Laboratorio

📌 Ubicación:

```
docs/images/
```

---

### ⚙️ Composer Install

![Composer Install](docs/images/composer.png)

---

### 🔄 Autoload Dump

![Autoload](docs/images/autodump.png)
![AutoloadComp](docs/images/dumpcode.png)

---

### ▶️ Resultado en Consola

![Resultado](docs/images/resultado.png)

---

### ⚠️ Error de Namespace

```php
use \App\User; // ❌ incorrecto
use App\User;  // ✔️ correcto
```

![Error](docs/images/error.png)

---

## 11. Arquitectura del Sistema

- Composer gestiona dependencias  
- PSR-4 mapea carpetas con namespaces  
- `vendor/autoload.php` carga clases  
- No se usa `require` manual  

---

## 12. Dificultades y Soluciones

- ❌ Class not found  
✔️ PSR-4 correcto  

- ❌ Autoload no actualizado  
✔️ `composer dump-autoload`  

- ❌ Namespace incorrecto  
✔️ Corrección de `use App\...`  

---

## 13. Gitignore y Buenas Prácticas

```gitignore
/vendor
/.env
```

📌 No subir `vendor/` porque:

- Se regenera con:
```bash
composer install
```

---

## 14. Conclusiones

- Composer automatiza la carga de clases  
- PSR-4 mejora organización  
- Se eliminó `require` manual  
- Código más limpio y profesional  

---

## 15. Referencias

- https://getcomposer.org/doc/  
- https://www.php-fig.org/psr/psr-4/  

---

## 📅 Fecha de Ejecución del Laboratorio

- 05 de mayo de 2026  

---

## 📌 Información del Estudiante (Footer)

> Este laboratorio ha sido desarrollado por el estudiante de la Universidad Tecnológica de Panamá:

- Nombre: Ahmed Diaz  
- Correo: ahmed.diaz@utp.ac.pa  
- Curso: Desarrollo de Software VII  
- Instructor: Irina Fong  

---
