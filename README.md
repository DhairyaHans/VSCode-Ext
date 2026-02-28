# Developing your first VS-code Extension

* To develop a VS-code extension, we need to install `Yeoman` and `generator-code` libraries, using-
    >  npm install --global yo generator-code
* Then run, to initialize a project environment 
    > yo code
* Then, enter the following details for a `typescript` project - 
    ```bash
        # ? What type of extension do you want to create? New Extension (TypeScript)
        # ? What's the name of your extension? HelloWorld
        ### Press <Enter> to choose default for all options below ###

        # ? What's the identifier of your extension? helloworld
        # ? What's the description of your extension? LEAVE BLANK
        # ? Initialize a git repository? Y
        # ? Which bundler to use? unbundled
        # ? Which package manager to use? npm

        # ? Do you want to open the new folder with Visual Studio Code? Open with `code`    
    ```
    this will initialize a project repo, for you
* Open the `src/extension.ts` file, and press `F5` (`Debug: Start Debugging`, using `Ctrl + Shift + P`) to compile and run the extension in new Extension Development Host Window
<BR> OR <BR>
Run, `npm run compile` to compile the code, and then open the compiled, `out/extension.js` file and press `F5` and select the environment as `VS code extension Host`
* Then, in the `VS Code Extension Host` environment, `Ctrl + Shift + P` and enter the name of your entension and press `ENTER` to run it

>**IMPORTANT NOTE**: The `F5` works, only when you have opened the Project folder as root, in the VS code

# Running the Extension through code - 
* Clone the repo and open it in VSCode as root folder, and run `npm i`
* Press `F5`, it will automatically open the `VS Code Extension Host`
* Press `Ctrl + Shift + P` and type the name of the extension, say - `helloWorld` to run the extension