# About
## Author
Mikaël ANDRE - Unified Communications Engineer at SFR Business
## License
These files `install_graylog.sh` and `graylog_variables.cfg` are distributed under GNU GPL v3 license, see LICENSE.
## Contact
Feel free to contact me by [GitHub](https://github.com/mikael-andre/Graylog/issues) if you have any issues or suggest features.

# Installation
## Prerequisites
* Processor type : 64Bits
* Operating System : CentOS
* OS versions : 6.5 to 6.7
* OS installation : Minimal
* Minimum RAM size : 1Go
* Minimum disk size : 60Go
## Quick guide
Create new files in your home directory:
```
touch ~/install_graylog.sh
touch ~/graylog_variables.cfg
```
Edit both files with Vi editor:
```
vi ~/install_graylog.sh
vi ~/graylog_variables.cfg
```
In Vi console, press `<I>` to go in edit mode,
* For install_graylog.sh file, paste content from [Github](https://github.com/mikael-andre/Graylog/blob/v1.5/install_graylog.sh),
* For graylog_variables.cfg file, paste content from [Github](https://github.com/mikael-andre/Graylog/blob/v1.5/graylog_variables.cfg)

Press `<ESCAPE>` to exit edit mode, type `:x` and press `<ENTER>` to save and close file. Give execute rights on install script:
```
chmod +x ~/install_graylog.sh
```
Depending the lauching mode, execute it with one of the following commands:
* In interactive mode: `~/install_graylog.sh -i`
* In automated mode: `~/install_graylog.sh -a ~/graylog_variables.cfg`