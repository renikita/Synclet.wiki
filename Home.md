# Synclet Wiki

Welcome to the **Synclet** Wiki! Here you will find all the necessary information to get started, use, and contribute to Synclet.

---

## Table of Contents

- [Introduction](#introduction)
- [Installation](#installation)
  - [Prerequisites](#prerequisites)
  - [Setup](#setup)
  - [Database Installation](#database-installation)
    - [MariaDB](#mariadb-setup)
    - [MySQL](#mysql-setup)
    - [DBeaver](#dbeaver-setup)
- [Features](#features)
- [Usage](#usage)
- [Contributing](#contributing)
- [License](#license)

---

## Introduction

**Synclet** is an automatic file synchronization manager that seamlessly syncs files from external sources (FTP, HTTP, Google Drive) to your PC. It features a user-friendly web interface for task management and performance monitoring. Built with **Spring Boot**, Synclet is designed for both beginners and professionals.

---

## Installation

### Prerequisites

To set up Synclet, ensure you have the following installed:

- **Java** (version 21 or higher)
- **Maven** (version 3.6.3 or higher)
- **MariaDB** or **MySQL**

### Setup

1. Clone the repository:

    ```bash
    git clone https://github.com/renikita/Synclet.git
    cd Synclet
    ```

2. Configure the database settings in `src/main/resources/application.properties`:

    ```properties
    spring.datasource.url=jdbc:mariadb://localhost:3306/Synclet_db?createDatabaseIfNotExist=true
    spring.datasource.username=root
    spring.datasource.password=root
    spring.jpa.hibernate.ddl-auto=update
    ```

3. Build the project:

    ```bash
    mvn clean install
    ```

4. Run the application:

    ```bash
    mvn spring-boot:run
    ```

---

## Database Installation

### MariaDB Setup

#### Linux

1. **Download and Install MariaDB:**
   - [MariaDB Download Link](https://mariadb.org/download/)
   - Follow the installation guide for your operating system.

2. **Start MariaDB Server:**
   ```bash
   sudo systemctl start mariadb
   ```

3. **Secure the Installation:**
   ```bash
   sudo mysql_secure_installation
   ```


#### Windows

1. **Download and Install MariaDB:**
   - Download MariaDB from the [official website](https://mariadb.org/download/).
   - Run the installer and follow the prompts.

2. **Start the MariaDB Service:**
   - Open the **Services** application by pressing `Win + R`, typing `services.msc`, and pressing Enter.
   - Locate **MariaDB**, right-click it, and select **Start**.

3. **Secure the Installation:**
   - Open the **Command Prompt** and run:
     ```cmd
     mysql_secure_installation
     ```


### MySQL Setup

#### Linux

1. **Download and Install MySQL:**
   - [MySQL Community Edition](https://dev.mysql.com/downloads/)

2. **Start MySQL Server:**
   ```bash
   sudo systemctl start mysql
   ```

3. **Secure the Installation:**
   ```bash
   sudo mysql_secure_installation
   ```


#### Windows

1. **Download and Install MySQL:**
   - Download MySQL from the [official website](https://dev.mysql.com/downloads/).
   - Run the installer and follow the prompts.

2. **Start the MySQL Service:**
   - Open the **Services** application by pressing `Win + R`, typing `services.msc`, and pressing Enter.
   - Locate **MySQL**, right-click it, and select **Start**.

3. **Secure the Installation:**
   - Open the **Command Prompt** and run:
     ```cmd
     mysql_secure_installation
     ```


### DBeaver Setup

1. **Download and Install DBeaver:**
   - [DBeaver Community Edition](https://dbeaver.io/download/)

2. **Connect to the Database:**
   - Open DBeaver and click **New Database Connection**.
   - Select **MariaDB** or **MySQL** from the list.
   - Enter the connection details (host, port, database name, username, and password).

3. **Test the Connection:**
   - Click **Test Connection** to verify everything is set up correctly.

---

## Features

- **User and Admin Management:** Seamlessly manage roles and permissions.
- **Authentication and Authorization:** Secure user authentication with Spring Security.
- **Data Synchronization:** Effortlessly sync files from multiple sources.
- **Responsive UI:** Built with Thymeleaf for an intuitive interface.
- **RESTful API:** For developers to integrate with external tools.

---

## Usage

1. Launch the application and navigate to:
   ```
   http://localhost:8080
   ```

2. Use the web interface to:
   - Create synchronization tasks.
   - Monitor file transfer progress.
   - Manage users and permissions.

3. API documentation is available at:
   ```
   http://localhost:8080/swagger-ui.html
   ```

---

## Contributing

We welcome contributions to enhance Synclet! To contribute:

1. Fork the repository.
2. Create a new branch:
    ```bash
    git checkout -b feature-branch
    ```
3. Commit your changes:
    ```bash
    git commit -m "Add feature XYZ"
    ```
4. Push to your branch:
    ```bash
    git push origin feature-branch
    ```
5. Open a pull request.

---

## License

Synclet is licensed under the MIT License. See the `LICENSE` file for details.

---

Thank you for using Synclet! If you have any questions, feel free to reach out via the [GitHub repository](https://github.com/renikita/Synclet/issues).