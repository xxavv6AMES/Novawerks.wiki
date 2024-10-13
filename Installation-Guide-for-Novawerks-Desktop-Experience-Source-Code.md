# Installation Guide for Novawerks Desktop Experience Source Code

Welcome to the Novawerks Desktop Experience (NDE) project! This guide will help you install the source code and provide tips for modifying it without affecting the original functionality.

_Please keep in mind that any changes made by unverified repository contributors will be held for review._

## Prerequisites

Before you begin, ensure you have the following installed on your machine:

- [.NET SDK 8.0](https://dotnet.microsoft.com/download/dotnet/8.0)
- [Visual Studio Code](https://code.visualstudio.com/)
- [WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/?form=MA13LH)
- [Auth0](https://www.nuget.org/packages/Auth0.AuthenticationApi)
- Git (for version control)

## Step 1: Cloning the Repository

To get the source code, you can either download the ZIP file or clone the repository using Git.

### Option A: Download ZIP
1. Go to the [Novawerks Desktop Experience GitHub Repository](https://github.com/xxavv6AMES/Novawerks).
2. Click on the green "Code" button.
3. Select "Download ZIP" and extract the files to your desired location.

### Option B: Clone the Repository
1. Open your terminal or command prompt.
2. Run the following command:
   ```bash
   git clone https://github.com/xxavv6AMES/Novawerks.git
   ```

## Step 2: Opening the Project

1. Open Visual Studio Code.
2. Click on `File` > `Open Folder…` and select the folder where you cloned or extracted the repository.

## Step 3: Restore Dependencies

Before you can run or modify the application, you need to restore the project dependencies.

1. Open a terminal within Visual Studio Code (`` Ctrl + ` ``).
2. Run the following command:
   ```bash
   dotnet restore
   ```

## Step 4: Build the Project

To ensure everything is set up correctly, build the project.

1. In the terminal, run:
   ```bash
   dotnet build
   ```

If the build completes successfully, you're ready to start modifying the code!

## Step 5: Modifying the Code Safely

To modify the source code without affecting the original functionality, follow these best practices:

### 1. **Create a New Branch**
   Before making any changes, create a new branch for your modifications:
   ```bash
   git checkout -b your-feature-branch
   ```

### 2. **Make Small, Incremental Changes**
   Instead of making large changes all at once, break your modifications into smaller, manageable chunks. This will help you identify issues more easily.

### 3. **Use Descriptive Commit Messages**
   When you're ready to save your changes, use clear and descriptive commit messages:
   ```bash
   git add .
   git commit -m "Added feature X"
   ```

### 4. **Test Your Changes**
   After making modifications, always run the application to ensure that everything works as expected:
   ```bash
   dotnet run
   ```

### 5. **Document Your Changes**
   If you introduce new features or modify existing ones, document your changes in the appropriate files (e.g., README, wiki pages).

### 6. **Avoid Direct Modifications to Core Functions**
   If you need to change core functionality, consider using inheritance or composition to extend or modify behavior without altering the original code directly.

## Step 6: Pushing Changes Back

Once you're satisfied with your modifications:

1. Push your changes back to the repository:
   ```bash
   git push origin your-feature-branch
   ```

2. Open a pull request on GitHub to merge your changes into the main branch.

---

Congratulations! You’ve successfully installed the Novawerks Desktop Experience source code and learned how to modify it safely. If you encounter any issues or have questions, feel free to reach out to the community or check the wiki for more information.

Happy coding! 🚀