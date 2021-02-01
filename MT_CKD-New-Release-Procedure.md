For the purposes of this documentation, the assumed MT_CKD release version is v3.4 (coming July 2020). The steps for a new release are:

1. Most of the continuum code is linked to the [LBLRTM repository](https://github.com/AER-RC/LBLRTM). Specifically, these files require the LBLRTM repository to be a submodule in the MT-CKD repository:

```
contnm.f90
lblparams.f90
phys_consts.f90
planet_earth.f90
```

Any development of these files should be done in the LBLRTM repository. Once modifications are committed to the `master` branch in LBLRTM, they should be pulled into the MT-CKD repo:

```
cd LBLRTM
git pull origin master
cd ..
git commit LBLRTM -m 'updated continuum'
```

A similar procedure should be followed for the `util_*.f90`, but that [submodule repository](https://github.com/AER-RC/aer_rt_utils) is updated infrequently.

For all other files, push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/MT_CKD.git
git branch v3.4
git checkout v3.4
... (copy over modified files)
git commit -a -m 'code changes for MT_CKD v3.4'
git push origin v3.4
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/MT_CKD/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/MT_CKD.git
... (copy over modified files)
git commit -a -m 'code changes for MT_CKD v3.4'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/MT_CKD/releases). Tag and Release Title should be `v3.4`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/MT_CKD/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/MT_CKD/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/MT_CKD/blob/master/README.md#cloning-the-latest-release) section and anything else that might refer to previous release)

5. Download Release/Tag into `/nas/project/rc_static/models/aer_cntnm` or model of interest

```
mkdir mt_ckd_3.4
cd mt_ckd_3.4
wget --output-document cntnm_v3.4.tar.gz https://github.com/AER-RC/MT_CKD/archive/v3.4.tar.gz
tar xvf cntnm_v3.4.tar.gz
mv MT_CKD-3.4 cntnm
```

6. Local version update

This procedure is identical to what is done for [LBLRTM](https://github.com/AER-RC/LBLRTM/wiki/LBLRTM-New-Release-Procedure).
