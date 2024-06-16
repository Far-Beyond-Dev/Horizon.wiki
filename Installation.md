#### Prerequisites
Before installing Horizon, ensure that you have the following prerequisites:

- Docker installed on your system.
- Git for cloning the Horizon repository.
- Basic understanding of Docker and containerized applications.

#### Installation Steps

1. Clone the Horizon repository from GitHub:

    ```bash
    git clone https://github.com/AstroVerse-Studios/Horizon.git
    ```

2. Navigate to the project directory:

    ```bash
    cd Horizon
    ```

3. Build and deploy the horizon service via docker-compose:

    ```bash
    docker-compose up --build
    ```

4. Follow the prompts to configure any necessary settings in the `server-config.json` file

For more detailed instructions and troubleshooting tips, refer to the [Installation Guide](installation.md).
