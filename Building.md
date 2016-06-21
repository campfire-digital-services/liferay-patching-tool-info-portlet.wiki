## Build Tools

Building this project from source requires the following tools:

* Oracle JDK 1.7+ (for Liferay Portal 6.1.x)
* Oracle JDK 1.8+ (for Liferay Portal 6.2.x, 7.0.x)
 * NOTE: Not tested with OpenJDK 1.7+
* Apache Maven 3.2.x+


## Build Steps

### Step 1. Checkout source from GitHub project

Checkout master or branch from GitHub project

#### Checkout master - Liferay Portal 6.1.20+

    $ git clone https://github.com/permeance/liferay-patching-tool-info-portlet.git
    Cloning into 'liferay-patching-tool-info-portlet'...
    . . .
    $ git status
    On branch master

#### Checkout branch 6.1.x - Liferay Portal 6.1.20+

    $ git clone https://github.com/permeance/liferay-patching-tool-info-portlet.git
    Cloning into 'liferay-patching-tool-info-portlet'...
    . . .
    $ cd liferay-patching-tool-info-portlet
    $ git checkout -b 6.1.x
    Switched to a new branch '6.1.x'
    $ git status
    On branch 6.1.x
    nothing to commit, working directory clean
    $ git branch
    * 6.1.x
      master

#### Checkout branch 6.2.x - Liferay Portal 6.2.10+

    $ git clone https://github.com/permeance/liferay-patching-tool-info-portlet.git
    Cloning into 'liferay-patching-tool-info-portlet'...
    . . .
    $ cd liferay-patching-tool-info-portlet
    $ git checkout -b 6.2.x
    Switched to a new branch '6.2.x'
    $ git status
    On branch 6.2.x
    nothing to commit, working directory clean
    $ git branch
    * 6.2.x
      master

#### Checkout branch 7.0.x - Liferay Portal 7.0.10+

    $ git clone https://github.com/permeance/liferay-patching-tool-info-portlet.git
    Cloning into 'liferay-patching-tool-info-portlet'...
    . . .
    $ cd liferay-patching-tool-info-portlet
    $ git checkout -b 7.0.x
    Switched to a new branch '7.0.x'
    $ git status
    On branch 7.0.x
    nothing to commit, working directory clean
    $ git branch
    * 7.0.x
      master

### Step 2. Build and package

Build "liferay-patching-tool-info-portlet-A.B.C.war" in the "targets" folder.

    % mvn -U clean package
