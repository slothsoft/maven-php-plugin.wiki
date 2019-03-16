# Fork Updates

For a detail view of all the updates done to this fork (or these forks), take a look at the [Git history](https://github.com/slothsoft/maven-php-plugin/commits/master).

The last comit of [php-maven](https://github.com/php-maven) was on Nov 22, 2012, the first of [slothsoft](https://github.com/slothsoft) on Mar 14, 2019. 

## Merged Repositories

This repository is a fork of <https://github.com/php-maven/maven-php-plugin>. Additionally, the following repositories were merged into it as well:

- <https://github.com/php-maven/phpmaven-common-parent>
- <https://github.com/php-maven/phpmaven-var-parent>
- <https://github.com/php-maven/phpexec-java>
- <https://github.com/php-maven/pear-java>

The changes to them are visible in the [Git history](https://github.com/slothsoft/maven-php-plugin/commits/master) as well.

The reasons for merging all these repositories are

- there is no plan to maintain these projects individually
- in fact there is no plan to maintain anything; it should just work as before
- multiple repositories mean problematic changes will do be noticed later in the pipeline - and by then it might be to late to find out what was the change that broke the build



## Merge Script

This command line script was used to merge the repositories into one.

```batch
call:moveRepositoryToSubfolder "php-maven" "phpmaven-var-parent"
call:moveRepositoryToSubfolder "php-maven" "phpmaven-common-parent"
call:moveRepositoryToSubfolder "php-maven" "phpexec-java"
call:moveRepositoryToSubfolder "php-maven" "pear-java"
goto:eof
  
:: This a function
:moveRepositoryToSubfolder
SET user=%~1
SET repository=%~2
 
:: Clone the repository that should be moved
git clone https://github.com/%user%/%repository%
cd %repository%
:: Remove the origin so we don't push on accident
git remote rm origin
 
:: Move everything into a subfolder and commit
mkdir %repository%
move ./* %repository%
FOR /D %%G IN (*) DO IF NOT (%%G==%repository%) move %%G %repository%
git add .
git commit -m "moved %repository% into its own folder"
 
:: Now move to the project all the repositories should be moved to
cd../maven-php-plugin/
:: Add the other directory as a branch and pull
git remote add repo-branch ../%repository%
git pull repo-branch master --allow-unrelated-histories
git remote rm repo-branch
  
:: Clean up and delete the created folder
cd..
rmdir %repository% /Q /s
goto:eof
```