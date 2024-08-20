For this, I use the sphinx version that comes in requirements.txt, since sphinx can be wildly different between versions. We can change that eventually if it fixes things.

To create the documentation locally, and check docstring immediately without the need to do a PR, go in the koala directory and use:
```
cd docs
rm -rf _build
make html
firefox _build/html/index.html
```

If you use another browser, replace firefox for it.

In the lastest main version, I am getting this issues:

```
Parameters #TODO
----------
/home/mbolivar/naive_user/koala/src/pykoala/rss.py:docstring of pykoala.rss.RSS:30: ERROR: Unexpected indentation.
/home/mbolivar/naive_user/koala/docs/index.rst:7: WARNING: Title underline too short.

Welcome to PyKoala's documentation!
=================================
/home/mbolivar/naive_user/koala/src/pykoala/corrections/flux_calibration.py:docstring of pykoala.corrections.flux_calibration.FluxCalibration.auto:27: ERROR: Unexpected indentation.
/home/mbolivar/naive_user/koala/src/pykoala/corrections/flux_calibration.py:docstring of pykoala.corrections.flux_calibration.FluxCalibration.auto:1: WARNING: Definition list ends without a blank line; unexpected unindent.
/home/mbolivar/naive_user/koala/src/pykoala/corrections/flux_calibration.py:docstring of pykoala.corrections.flux_calibration.FluxCalibration.auto:1: WARNING: Inline strong start-string without end-string.
/home/mbolivar/naive_user/koala/src/pykoala/corrections/flux_calibration.py:docstring of pykoala.corrections.flux_calibration.FluxCalibration.get_response_curve:11: ERROR: Unexpected indentation.
```