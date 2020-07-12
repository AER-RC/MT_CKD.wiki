# SVN Checkout

```
% hostname
rd47
% pwd
/rd47/scratch/RC/Git_Migration
% svn co https://svn.aer.com/svn/aer/project/RD/CNTNM/trunk/ mt_ckd
```

# Authors List

```
% pwd
/rd47/scratch/RC/Git_Migration/mt_ckd
% svn log -q | awk -F '|' '/^r/ {sub("^ ", "", $2); sub(" $", "", $2); print $2" = "$2" <"$2">"}' | sort -u > authors-mt_ckd.txt
% mv authors-mt_ckd.txt ../
% cd ..
% mkdir Git_MT_CKD
% mv authors-mt_ckd.txt Git_MT_CKD/
% cd Git_MT_CKD/
% echo "(no author) = no_author <no_author@no_author>" >> authors-mt_ckd.txt
% cat authors-mt_ckd.txt
 =  <>
jdelamer = jdelamer <jdelamer>
kcadyper = kcadyper <kcadyper>
malvarad = malvarad <malvarad>
mshep = mshep <mshep>
rpernak = rpernak <rpernak>
(no author) = no_author <no_author@no_author>
```

# Conversion to Git Repository

`svn2git https://svn.aer.com/svn/aer/project/RD/CNTNM --authors authors-mt_ckd.txt --no-minimize-url`

# Linking Submodules and External Source Code

H/T to [StackOverflow thread](https://stackoverflow.com/a/7597867) for this solution. The continuum is dependent on code that is maintained in the [LBLRTM repository](https://github.com/AER-RC/LBLRTM), so for more consolidated development, we just reference those files in this repo:

```
% git submodule add https://github.com/AER-RC/LBLRTM
% git submodule add https://github.com/AER-RC/aer_rt_utils

% pwd
/rd47/scratch/RC/Git_Migration/Git_MT_CKD/src
% ln -s ../LBLRTM/src/phys_consts.f90
% ln -s ../LBLRTM/src/planet_earth.f90
% ln -s ../LBLRTM/src/contnm.f90
% ln -s ../LBLRTM/src/lblparams.f90

% pwd
/rd47/scratch/RC/Git_Migration/Git_MT_CKD
% git add .gitmodules src/contnm.f90
% git add .gitmodules src/planet_earth.f90
% git add .gitmodules src/lblparams.f90
% git add .gitmodules src/phys_consts.f90
```

# Push to Git Remote

```
% git remote add origin git@github.com:AER-RC/mt-ckd.git
% git push -u origin master
% git push --tags origin
```