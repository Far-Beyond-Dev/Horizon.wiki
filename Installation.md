# Prerequisites

Before installing Horizon, ensure that you have the following prerequisites:

- Docker installed on your system.
- Git for cloning the Horizon repository.
- Basic understanding of Docker and containerized applications.

# Installation Steps

1. Clone the Horizon repository from GitHub:

    ```bash
    git clone https://github.com/AstroVerse-Studios/Horizon.git
    ```
    ![image](https://github.com/user-attachments/assets/e48ce2eb-28f6-44aa-800c-7c0b7c79eb94)


2. Navigate to the project directory:

    ```bash
    cd Horizon
    ```
    ![image](https://github.com/user-attachments/assets/4a186d60-3da6-44b1-8e4c-c21c23360dd7)


3. enter WSL or open the project in a [VSCode Devcontainer](https://code.visualstudio.com/docs/devcontainers/containers#_open-an-existing-workspace-in-a-container)

    ```bash
    wsl
    ```

4. Run the following to install deps

    Debian (Or the DevContainer)
    ```bash
    ./installers-deb.sh
    ```
    ![image](https://github.com/user-attachments/assets/74a91770-25f8-43fc-97f3-202136b46250)

    Alpine
    ```bash
    ./installers-alpine.sh
    ```

    Arch Linux
    ```bash
    ./installers-arch.sh
    ```

5. Use cargo to compile and run Horizon

    ```bash
    cargo run
    ```
    ![image](https://github.com/user-attachments/assets/aacdec93-88ff-4d51-a206-96b9d6a316eb)


6. Follow the prompts to configure any necessary settings in the `server-config.json` file.

