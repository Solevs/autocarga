## 📸 Capturas del Laboratorio

📌 Todas las imágenes se encuentran en:

```
docs/images/
```

---

### ⚙️ Instalación de Dependencias (Composer)

![Composer Install](docs/images/composer.png)

✔️ Se ejecuta `composer install` para generar la carpeta `vendor/`

---

### 🔄 Generación del Autoload

![Autoload Dump](docs/images/dump.png)

✔️ Se ejecuta `composer dump-autoload` para actualizar el autoload

![Autoload DumpCode](docs/images/dumpcode.png)


---

### ▶️ Ejecución del Proyecto

![Resultado](docs/images/resultado.png)

✔️ Se ejecuta el archivo `prueba.php` mostrando la salida correcta

---

### ⚠️ Error Detectado (Namespace incorrecto)

![Error](docs/images/error.png)

❌ Problema:
```php
use \App\User;
```

✔️ Solución:
```php
use App\User;
```

📌 Se eliminó la barra `\` inicial ya que generaba conflicto en la resolución del namespace.

---
