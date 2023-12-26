# OpenBC-Web

Website of OpenBC

## Table of Contents

-   [Getting Started](#getting-started)
    -   [Prerequisites](#prerequisites)
    -   [Installation](#installation)
    -   [Recommended VS Code Extensions](#recommended-vs-code-extensions)
-   [Development](#development)
    -   [Running Locally](#running-locally)

## Getting Started

To set up the project locally on your system, please follow the steps below:

### Prerequisites

Before proceeding with the installation, make sure you have the following prerequisites:

-   [Node.js](https://nodejs.org/) (LTS version 20)
-   [VS Code](https://code.visualstudio.com/)
-   **SSH Key Setup:** Ensure that you have set up your SSH key for authentication. If you haven't done this yet, follow the [GitHub guide on generating and adding SSH keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) before starting the project installation.

### Installation

1. Clone the repository:

    ```bash
    git clone git@github.com:OpenBCca/openbc-web.git
    ```

2. Navigate to the project directory:

    ```bash
    cd openbc-web
    ```

3. Install dependencies(can skip if you want to use docker instead):

    ```bash
    npm install
    ```

### Recommended VS Code Extensions

For an optimal development experience, consider installing the following VS Code extensions. They are recommended for this workspace:

-   [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
-   [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
-   [Flutter Color](https://marketplace.visualstudio.com/items?itemName=circlecodesolution.ccs-flutter-color)
-   [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker)

Install these extensions either through the VS Code Extensions sidebar or by running the following commands in the terminal:

```bash
code --install-extension esbenp.prettier-vscode
```

```bash
code --install-extension dbaeumer.vscode-eslint
```

```bash
code --install-extension circlecodesolution.ccs-flutter-color
```

```bash
code --install-extension streetsidesoftware.code-spell-checker
```

## Development

### Running Locally

To run the project locally, follow these steps:

1. In the VS Code terminal, start the development server using the following command:

    ```bash
    npm start
    ```

    or 

    ```bash
    docker-compose up
    ```

   If you wish to use docker

2. Open your web browser and navigate to [http://localhost:3000](http://localhost:3000).

The project is now running locally, and you can view it in your browser. Keep the terminal open to maintain the project's active state.



