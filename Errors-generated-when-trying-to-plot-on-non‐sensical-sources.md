Note, it's not clear whether it is worth while to catch errors for sources that are unrealistic.  Hypothetically, I wonder if catching these errors may lead to catching other things where if it crashed instead it would actually help troubleshooting...


### Velocity field fails for a SoFiA source that is not real:
On UGC7012 test case:
```
	Making velocity field.
Traceback (most recent call last):
  File "/Users/hess/test_py311/.venv/bin/sofia_image_pipeline", line 8, in <module>
    sys.exit(main())
             ^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/src/image_pipeline.py", line 194, in main
    make_images.main(source, src_basename, opt_view=opt_view, suffix=suffix, sofia=sofia, beam=beam,
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/src/make_images.py", line 1167, in main
    make_mom1(source, src_basename, cube_params, patch, opt_head, opt_view, HIlowest, suffix=suffix, sofia=2,
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/src/make_images.py", line 540, in make_mom1
    cf = ax1.contour(mom1_d, colors=clevels, levels=levels, linewidths=0.6, transform=ax1.get_transform(cubew))
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/astropy/visualization/wcsaxes/core.py", line 264, in contour
    transform_contour_set_inplace(cset, transform)
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/astropy/visualization/wcsaxes/utils.py", line 175, in transform_contour_set_inplace
    vertices = transform.transform(vertices)
               ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/matplotlib/transforms.py", line 1505, in transform
    res = self.transform_affine(self.transform_non_affine(values))
                                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/matplotlib/_api/deprecation.py", line 300, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/matplotlib/transforms.py", line 2429, in transform_non_affine
    return self._b.transform_non_affine(self._a.transform(values))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/matplotlib/_api/deprecation.py", line 300, in wrapper
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/matplotlib/transforms.py", line 2429, in transform_non_affine
    return self._b.transform_non_affine(self._a.transform(values))
                                        ^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/astropy/visualization/wcsaxes/transforms.py", line 123, in transform
    x_in, y_in = input_coords[:, 0], input_coords[:, 1]
                 ~~~~~~~~~~~~^^^^^^
  File "/Users/hess/test_py311/.venv/lib/python3.11/site-packages/astropy/units/quantity.py", line 1302, in __getitem__
    out = super().__getitem__(key)
          ^^^^^^^^^^^^^^^^^^^^^^^^
IndexError: index 0 is out of bounds for axis 1 with size 0
```