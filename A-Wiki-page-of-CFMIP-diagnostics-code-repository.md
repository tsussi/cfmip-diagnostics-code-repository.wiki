# Instructions to your diagnostics code repository to be in [CFMIP diagnostics code catalogue (Tsushima et al.,to be submitted)](https://github.com/tsussi/cfmip-diagnostics-code-repository).
## Build a repository in GitHub
   1. Sign up for GitHub (Create an account) [[https://github.com/]]
   2. Create a repository
      * Click 'New repository' button at the right side of the page of the main page (You can get there by clicking the octoCat icon at the top-left of the GitHub page)
         * Give a repository name which references your diagnostics in Description
         * Choose "Public", "The BSD 3-Clause License"
         * Click 'Create repository'
      * Clone the repository to your local machine
         * Move to a local directory where you want to maintain your local copy of repository, then 
         * %git clone 'your repository URL (https)' : 
            * (The http address of your repository URL can be found by navigating to the repository home page or GitHub, selecting the 'Clone or download' option, then clicking a 'use http'. That will display URL to use for git clone commands. For example, the address of this repository is https://github.com/tsussi/cfmip-diagnostics-code-repository.git) 
      * Create directories and files under the cloned directory
         * Please place your codes under 'code/"your programming language"', (e.g. ~/github/crem/code/python/cloud_regime_error_metric_calc.py)
         * You can place image files within the repository so that these files can be inserted into a Wiki page (e.g. ~/github/crem/images/cremr.png )
      * %git add 'directory name' (and/or 'file name') : Make git track new directories and files. (Giving a directory name will make git track all files/directories underneath it. You can also use wildcard to add multiple files/directories.)
      * %git commit -m 'Descriptions of the change' : Commit changes to your local copy of the repository.
      * %git push : Push changes on your local repository to a remote repository.
         * By default, the address to fetch and the address to push is the same. You can find them by %git remote -v
         * If you get an error message, you may have to modify the address to push to non-https (ssh), then push:
            * Your repository URL (ssh) can be found by navigating to the repository home page on GitHub, selecting the 'clone or download' option, then clicking the 'use SSH'. That will display the URL to use for git push commands.
            * %git remote set-url --push origin 'your repository URL (ssh)', then
            * %git push

## Add info to a repository
* Provide info to README

Please provide following info in README.
An example is at: https://github.com/tsussi/cloud-regime-error-metric/blob/master/README.md
   1.   A short description of your diagnostic
   2.   The reference
   3. 	Info about input and output of your code

   3-1. Input
      *	model variables
         *	Variable names (use CF standard names and variable names in CMIP, if available), CMOR labels (if available), data frequency, Unit 
         *	Format to be read in (The assumption is netCDF format for CMIP. If it is not nc format for CMIP and any conversion is necessary, please provide instruction.)
      *	observational variables (if your code reads in observational data) 
         * Variable names which are necessary for your diagnostics (use CF standard names and variable names in CMIP, if possible)
         * Web address where the data can be obtained
         * Format to be read in
         * If any conversion is necessary, please provide instruction 

   3-2.	Output
      *	What is the output? Is the output a data file or a figure? 
      *	What is the format?

* Describing your diagnostic in a wiki page

This will help users to understand your diagnostic and benefits of using it: You can create a Wiki page by clicking 'Wiki' button in the middle of the buttons at the top (See an example: https://github.com/tsussi/cloud-regime-error-metric/wiki)

**How to draw a table in Readme/Wiki** 
![](https://github.com/tsussi/cfmip-diagnostics-code-repository/blob/master/images/How_to_draw_a_table.png)

You can see how the table looks like in https://github.com/tsussi/cloud-regime-error-metric. You can also look at the page in a 'Writing' view in ‘Raw’ mode.

**How to add a figure to Readme/Wiki**

1. 'Upload' an image file to your repository
1. Type '![ ]( )' and inside the '( )' type the address of the image file. For example, the address of my image above is 'https://github.com/tsussi/cfmip-diagnostics-code-repository/blob/master/images/How_to_draw_a_table.png' 

## To add your diagnostic to the CFMIP diagnostics code catalogue
Please read :  http://cfmip.metoffice.com/CFMIP_diag.html