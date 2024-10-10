# OWN3D Pro Desktop Wiki

Welcome to the **OWN3D Pro Desktop Wiki**! This guide is designed to provide detailed instructions and explanations for developers working on the OWN3D Pro Desktop application. Whether you're diving into frontend development, desktop-specific features, or handling releases, this wiki will help you navigate key processes like testing, debugging, and release management.

> [!IMPORTANT]  
> This documentation is intended **only for developers** working on the OWN3D Pro Desktop project. If you're a customer or seeking general assistance, please refer to our [official README](https://github.com/own3d/desktop#own3d-pro-desktop) file for user guides and instructions.

## Frontend Development

For testing the frontend locally, you can launch the application using the following command. It will start the frontend in **localhost mode**:

```bash
PS C:\Users\Ghost\AppData\Local\own3d_desktop> .\own3d-desktop.exe -- --localhost
```

This will allow you to debug and work with the pro-frontend in the desktop context.

## Desktop Development

To work on the desktop-specific aspects of the application, use the following command from your local repository. This will start the desktop app in **localhost mode**:

```bash
C:\Users\Ghost\git\own3d-desktop>yarn start -- -- --localhost
```

### Requesting Developer Tools

In OWN3D Pro Desktop there are two developer tools available, the Main Window and the Web View. Usually for frontend development you will want to request the webview developer tools. You can do this by running the following command:

```bash
--devtools
```

Get the main window developer tools with:

```bash
--devtools=main
```

Get all available developer tools with:

```bash
--devtools=all
```

## Release Management

Details on release management will be explained here soon.
