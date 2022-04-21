Welcome to the SoFiA Image Pipeline wiki!

Troubleshooting
---------------

#### The `-m` option doesn't produce a combined image.

Try typing `which convert`.  If you have karma/kvis installed (common for viewing HI radio cubes), then it may return: \
`/usr/local/karma/bin/convert`

If this is the case, you need to find where ImageMagick is installed.  If you installed with Homebrew the path may be something like: \
`/usr/local/Cellar/imagemagick/7.1.0-13/bin/convert`

To create the combined image, add the correct path after the `-m` option on the command line.