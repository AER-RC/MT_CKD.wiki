For the purposes of this documentation, the assumed MT_CKD release version is v3.4 (coming July 2020). The steps for a new release are:

1. Push new code to a branch and submit merge/pull request:

```
git clone --recursive git@github.com:AER-RC/mt-ckd.git
git branch v3.4
git checkout v3.4
... (copy over modified files)
git commit -a -m 'code changes for MT_CKD v3.4'
git push origin v3.4
```

Merging and pulling should be done in the [web interface](https://github.com/AER-RC/mt-ckd/branches).

Alternatively, commit and push new code to master branch:

```
git clone --recursive git@github.com:AER-RC/mt-ckd.git
... (copy over modified files)
git commit -a -m 'code changes for MT_CKD v3.4'
git push origin master
```

2. Draft a [new release](https://github.com/AER-RC/mt-ckd/releases). Tag and Release Title should be `v3.4`, and Target should be `master`. What's New bullets should be added in description.

3. Update Wiki pages (certainly [What's New](https://github.com/AER-RC/mt-ckd/wiki/What's-New), possibly others like [References and Publications](https://github.com/AER-RC/mt-ckd/wiki/References-and-Publications))

4. update `README.md` files ([Cloning the Latest Release](https://github.com/AER-RC/mt-ckd/blob/master/README.md#cloning-the-latest-release) section and anything else that might refer to previous release)

5. Download Release/Tag into `/nas/project/rc_static/models/aer_cntnm` or model of interest

```
mkdir mt_ckd_3.4
cd mt_ckd_3.4
wget --output-document cntnm_v3.4.tar.gz https://github.com/AER-RC/mt-ckd/archive/v3.4.tar.gz
tar xvf cntnm_v3.4.tar.gz
mv mt-ckd-3.4 cntnm
```

8. pull release into local version (automated every Sunday evening)

```
cd /nas/project/rc/rc1/cntnm_local_version
git pull
```

9. build local version (automated every Sunday evening)
