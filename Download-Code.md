https://help.github.com/en/articles/cloning-a-repository

## [Clone Repository](https://help.github.com/en/articles/cloning-a-repository)
- Method1: Command line GIT
  - Download and install https://git-scm.com/downloads
  - Goto desired folder location
  - type `git clone https://github.com/mclim9/rssd.git`
- Method2: Windows GUI GIT
  - Download and install https://git-scm.com/downloads
  - Download and install https://tortoisegit.org/
    - Goto desired directory and right click mouse[![](https://paulbouwer.files.wordpress.com/2011/01/git_part3_clone4.png)](https://tortoisegit.org/)
    - Enter URL: https://github.com/mclim9/rssd.git [![](https://tortoisegit.org/docs/tortoisegit/images/GitClone.png)](https://tortoisegit.org/docs/tortoisegit/tgit-dug-clone.html)

## Make Code editable
- Make Developer Version
  - Open command prompt in newly created `rssd` directory
  - Verify setup.py file is in directory
  - type `pip install -e .`
    - _default library_ location is LIB\\site-packages\\rssd\\
    - above command will delete code in _default directory_
    - above command redirects rssd imports to this directory
    - type `pip list` to verify