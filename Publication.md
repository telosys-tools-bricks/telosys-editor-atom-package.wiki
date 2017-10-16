## Atom package publication

The publication is managed by the **`apm`** command (Atom Package Manager)

### 1 - Get the package source with Git 

The git project must exist locally 

**`git clone https://github.com/xxxx/yyy`**

### 2 - Publication 

Prerequisites : 

 You must have an Atom token before publishing 
 Visit your account : .

  [https://atom.io/account](https://atom.io/account)

  redirects to the OAuth authorization page 

  connect with GitHub account ( read only access )

  get your token 

Check the current folder contains the 'package.json' file 

Command line :  

**`apm publish major `**

`major` : will increment the major version ( eg : '2.x.x' --> '3.x.x' )

Use **`apm publish -h`** for more information 



