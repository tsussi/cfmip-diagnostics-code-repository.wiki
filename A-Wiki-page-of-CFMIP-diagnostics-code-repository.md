## How to build a repository in GitHub
   1. Sign up for GitHub (Create an account) [[https://github.com/]]
   2. Create a repository
      * Create a frame of your repository 
         * Click 'New repository' button at the right side of the page of the main page (You can get there by clicking the octoCat icon at the top-left of the GitHub page)
            * Give a repository name, references for your diagnostics in Description
            * Choose "Public", "The BSD 3-Clause License"
            * Click 'Create repository'
      * Clone the repository to your local machine
         * Move to a local directory where you want to have your repository, then 
         * %git clone 'https address of your repository' : (The address can be found if you click 'Clone or download' button. For example, the address of this repository is https://github.com/tsussi/cfmip-diagnostics-code-repository.git) 
      * Create directories and files under the cloned directory
         * Please place your codes under code/'your programming language', (e.g. ~/github/crem/code/python/cloud_regime_error_metric_calc.py)
         * You can place image files under the repository so that these files can be inserted to a Wiki page (e.g. ~/github/crem/images/cremr.png )
      * %git add 'directory name' (and/or 'file name') : Make new directories and files recognized by git. (Giving a directory name will let git to recognize all files/directories under. You can also use wildcard to add multiple files/directories.)
      * %git commit -m 'Descriptions of the change' : Make the changes under the directory ready to update.
      * %git push : Push changes on your local repository to a remote repository.
         * By default, the address to fetch and the address to push is the same. You can find them by %git remote -v
         * If you get an error message, you may have to modify the address to push to non-https, then push. For example, 
            * %git remote set-url --push origin git@github.com:tsussi/cfmip-diagnostics-code-repository.git , then
            * %git push
      * Create a wiki page: You can create a Wiki page by clicking 'Wiki' button in the middle of the buttons at the top

[CFMIP diagnostics code catalogue (Tsushima et al.,to be submitted)](https://github.com/tsussi/cfmip-diagnostics-code-repository)
