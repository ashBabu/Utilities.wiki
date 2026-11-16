* Install the [OpenUSD](https://github.com/PixarAnimationStudios/OpenUSD). This will help in viewing, editing the USD files using `usdview` and `usdedit` respectively. 
* Add the following to `~/.bashrc`

		`export PYTHONPATH="${PYTHONPATH}:/home/ash/Ash/repo/general/OpenUSD/install_dir/lib/python3.12/site-packages"
		export PATH="${PATH}:/home/ash/Ash/repo/general/OpenUSD/install_dir/bin"`
* If `pyside6` latest version is installed, then add `export PYTHONSTARTUP=/dev/null` to `~/.bashrc`
* `python3 -m pip install manifold3d`

### Examples 
There are quite a few examples available in [sewer_network](https://github.com/ashBabu/Utilities/tree/master/sewer_network). The [sewer_network.py](https://github.com/ashBabu/Utilities/blob/master/sewer_network/sewer_network.py) reads from a yaml file and uses the other python scripts to build a sewer network
￼
