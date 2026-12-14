## Project Web Generator

Project Web Generator is a Python CLI tool that helps developers quickly create a structured web project with their preferred CSS framework. Users can navigate the selection using arrow keys and confirm their choice with Enter.

## Prerequisites

Ensure you have the following installed on your system:
- Node.js (with `pnpm` or `npm`)
- Python 3 (added to system PATH)

## Usage

Run the tool directly without global installation using `pnpm`:

```sh
pnpm create @novalhikari/webgen@latest
```

Alternatively, using `npm`:

```sh
npm create @novalhikari/webgen@latest
```

Follow the on-screen instructions to configure and generate your project.

## Features

- **Automatic Project Scaffolding**: Generates a structured web project directory based on user input.
- **CSS Framework Selection**:
  - **Manual CSS** (for HTML + CSS projects)
  - **Bootstrap** (for HTML + CSS projects)
  - **Tailwind CSS** (for HTML + CSS and React projects)
  - **Custom CSS** (for React projects)
- **Interactive CLI Interface**: Navigate options using arrow keys and press Enter to confirm.
- **Essential Boilerplate Files**:
  - **HTML + CSS**: `index.html`, `style.css`, `script.js`
  - **React**: `index.html`, `App.jsx`, `App.css`, `main.jsx`, `index.css`, `vite.config.js`, `package.json`
- **Automatic Dependency Installation**: Installs required packages such as React, Vite, and Tailwind CSS when selected.

## Contributing

Feel free to fork this repository and submit pull requests to improve the project.

## Development Notes

This project is actively maintained and improved.

## License

This project is licensed under the MIT License.
