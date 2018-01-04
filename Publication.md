## Atom package publication

The package publication is managed by the **`apm`** command (Atom Package Manager) and **`git`**.


### 1 - Get the package source with Git 

The git project must exist locally 

Clone the project from GitHub : 

**`git clone https://github.com/xxxx/yyy`**

Check the current folder contains the 'package.json' file 


### 2 - Prerequisite : Atom token 

  You must have an **Atom token** before publishing 

  Check your Atom account : [https://atom.io/account](https://atom.io/account) ( this URL redirects to the OAuth authorization page )

  Connect with GitHub account ( read only access )

  Get your Atom token 

  The Atom token is kept in your workstation

### 3 - Publication 

Command line :  

**`cd  telosys-editor-atom-package`**

**`apm publish major `** or **`apm publish minor`** or **`apm publish patch`**

`major` : will increment the major version ( eg : '2.x.x' --> '3.x.x' )

`minor` : will increment the minor version ( eg : 'x.2.x' --> 'x.3.x' )

Use **`apm publish -h`** for more information 

    The first time apm will ask for the token.

    When the prompt "Token>" is printed by apm enter the Atom token 

**apm** launches the publication... 

It does the following actions :  

* Change the version in the file "package.json"
* Git : Commit the change and Push on GitHub
* Git : Creates a tag "vXXX" with the new version on GitHub ( see "Releases" on GitHub ) 
* Register/update the package on the Atom web site ( see [https://atom.io/packages/](https://atom.io/packages/) )
  
### 4 - Result 
[https://atom.io/packages/telosys](https://atom.io/packages/telosys)




### Further information

Under Windows the Atom token is stored in the Windows Credential Manager (so you only need to enter it once)