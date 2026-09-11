# 🧾 Budget App Wiki

Bienvenido a la documentación oficial de **Budget App**, una herramienta profesional diseñada para la gestión de presupuestos comerciales, optimizada para la eficiencia y el orden en tu flujo de trabajo.

---

## 🚀 Descripción General
Budget App es una aplicación de escritorio multiplataforma desarrollada en **Python** y **PySide6** (Qt for Python). Su objetivo es permitir a profesionales y empresas crear, gestionar y exportar presupuestos de manera sencilla, ofreciendo opciones de almacenamiento flexible tanto local como remoto.

## ✨ Características Principales
- **Gestión Integral**: Crea, edita y organiza presupuestos comerciales.
- **Perfiles Fiscales**: Almacena y gestiona múltiples perfiles de empresas con sus respectivos datos legales.
- **Base de Datos Híbrida**: 
  - **Local**: Persistencia inmediata mediante **SQLite**.
  - **Remota**: Sincronización con servidores **MySQL**.
- **Exportación Profesional**: Genera documentos **PDF** listos para enviar a clientes.
- **Interfaz Bilingüe**: Soporte nativo completo para **Español** e **Inglés**.
- **Arquitectura Robusta**: Código organizado siguiendo principios de **Clean Architecture**.

---

## 🏗️ Arquitectura del Proyecto
El proyecto implementa una estructura inspirada en **Clean Architecture**, dividiendo las responsabilidades para facilitar el mantenimiento y la escalabilidad:

### Capas del Sistema:
1.  **Core (Dominio)**:
    - `core/model`: Entidades de negocio (`Budget`, `BudgetLine`, `Company`).
    - `core/records`: Objetos de transferencia de datos (DTO) para la comunicación con repositorios.
2.  **Application (Casos de Uso)**:
    - Contiene la lógica de presentación y el `BudgetViewModel` que orquesta la UI.
3.  **Infrastructure (Implementación)**:
    - `infrastructure/database`: Drivers y lógica para SQLite y MySQL.
    - `infrastructure/services`: Servicios externos como el generador de PDF.
    - `infrastructure/ui`: Vistas de Qt (widgets, diálogos) y estilos CSS/QSS.

---

## 🛠️ Stack Tecnológico
- **Lenguaje**: Python 3.x
- **UI Framework**: PySide6 (Qt)
- **Persistencia**: SQLite, MySQL (PyMySQL)
- **Generación de Reportes**: ReportLab / FPDF (dependiendo de la versión)
- **Empaquetado**: PyInstaller

---

## 💻 Desarrollo e Instalación

### Requisitos Previos
- Python 3.9 o superior.
- Git.

### Configuración del Entorno
1. Clona el repositorio:
   ```bash
   git clone https://github.com/ManuelAf-ConnectApp/BudgetApp.git
   ```
2. Instala las dependencias:
   ```bash
   pip install -r requirements.txt
   ```
3. Ejecuta la aplicación:
   ```bash
   python main.py
   ```

---

## 📦 Despliegue y Empaquetado
Budget App incluye scripts automatizados para generar instaladores nativos en los tres sistemas operativos principales:

### 🍎 macOS
Genera un bundle `.app` y un instalador `.dmg`:
```bash
bash build_mac_installer.sh
```

### 🪟 Windows
Genera un bundle portable y un instalador `.exe` (requiere Inno Setup):
```bat
build_windows_installer.bat
```

### 🐧 Linux
Genera una estructura de bundle y, opcionalmente, un archivo `AppImage`:
```bash
bash build_linux_installer.sh
```

---

## 🌍 Idiomas
La aplicación detecta el idioma del sistema o permite el cambio manual a través de la configuración. Actualmente soporta:
- 🇪🇸 Español
- 🇺🇸 Inglés

---

## 📜 Licencia
Este proyecto está bajo la licencia **Apache License 2.0**. Puedes consultar los detalles en el archivo [LICENSE](LICENSE).

---

> **Nota para Desarrolladores**: Si deseas contribuir, por favor revisa la estructura de carpetas y asegúrate de mantener la separación de conceptos entre la lógica de negocio y la interfaz de usuario.
