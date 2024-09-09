[![LcfherShell](https://github.com/LcfherShell/local_svg/blob/main/lcfhershell.svg)](https://github.com/LcfherShell)
# SuperNano

<img src="https://repository-images.githubusercontent.com/847198464/b36c0223-b3fa-4846-8f82-21e1b48d7021" alt="SuperNano" style="max-width: 100%; height: auto;" />

**SuperNano** is a console-based text editor designed to simplify file and directory management directly from the command line. Using `win-curses`, this application offers an interactive and functional user interface in a text-based environment. Below, you will find complete documentation regarding the features, setup, and usage guide for SuperNano.

## Table of Contents

1. [Main Features](#main-features)
2. [Installation](#installation)
3. [Usage Guide](#usage-guide)
   - [User Interface](#user-interface)
   - [Commands and Shortcuts](#commands-and-shortcuts)
4. [Development and Contribution](#development-and-contribution)
5. [Troubleshooting](#troubleshooting)
6. [Demo](#demo)
7. [License](#license)

## Main Features

- **Interactive User Interface**: Utilizes `win-curses` to provide a responsive and easy-to-use text-based interface.
- **File Management**: Manage files and directories with the ability to open, save, and delete files.
- **Undo/Redo**: Offers undo and redo features to manage text changes.
- **File Search**: Search for files and directories within the selected folder.
- **Customization**: Supports customizable display and functionality based on the user's needs.

## Installation

### Prerequisites

- Python 3.6 or newer
- Latest version of Pip

### Installation Steps

1. **Clone the Repository**

   ```bash
   git clone https://github.com/LcfherShell/SuperNano.git
   cd supernano
   ```

2. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

3. **Run the Application**

   ```bash
   python supernano.py <path-to-directory-or-file>
   ```

## Usage Guide

### User Interface

The application has several main elements:

- **File Menu**: Displays a list of files and directories in the current location.
- **Search Box**: Allows users to search for files by name.
- **Text Block**: The main area for displaying and editing the content of files.
- **Current Directory Box**: Shows the current directory.
- **Footer**: Provides information on available keyboard shortcuts.

### Commands and Shortcuts

- **Ctrl + S**: Save the currently opened file.
- **Ctrl + D**: Delete the currently selected file.
- **Ctrl + Z**: Undo the last change.
- **Enter**: Select a file or directory from the menu.
- **Backspace**: Return to the previous directory.

## Development and Contribution

If you're interested in contributing to the development of SuperNano, please follow these steps:

1. **Fork the Repository**: Create a copy of the repository for your personal development.
2. **Create a New Branch**: Create a new branch for the feature or fix you propose.
3. **Make Changes**: Implement the desired features or fixes.
4. **Push and Pull Request**: Submit a pull request for review.

## Troubleshooting

If you encounter issues with SuperNano, consider the following steps:

- **Check the Logs**: Look at the log file to see if any errors are detected.
- **Verify Path and Connections**: Ensure the path being used is valid and accessible.
- **Check the Documentation**: Visit the wiki page for guidance and solutions to common problems.

## Demo

[Download Video](https://github.com/LcfherShell/SuperNano/blob/main/demo/ccccc.mp4)
This video demonstrates SuperNano's user interface, including file navigation, text editing, as well as the undo/redo feature. Make sure you watch to understand the flow of using this app!

## License

SuperNano is licensed under the [MIT License](LICENSE). See the LICENSE file for more details.

---