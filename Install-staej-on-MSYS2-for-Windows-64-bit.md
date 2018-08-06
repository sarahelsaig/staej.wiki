## Preparation

You are expected to have a working user interface as provided by the Ubuntu installer in normal installation. I've tested these instructions on a fresh installation of _Ubuntu 18.04 "Bionic Beaver"_ from the official website. Note that it did now work on a Live boot. Note that it did not work for me on _Ubuntu 18.04 for Windows 10_ and probably wouldn't work on a _Ubuntu Server_ installation either for the same reason.
You may need the Ubuntu Media package, though in my testing there was no need to install it explicitly.

## Installation

```bash
# Include x64 binaries
export PATH="$PATH:/mingw64/bin"

# Fetch other repo depends
pacman -S git mingw-w64-x86_64-gcc mingw-w64-x86_64-python3 mingw-w64-x86_64-python3-pip mingw-w64-x86_64-gtk3 mingw-w64-x86_64-python3-gobject mingw-w64-x86_64-pygobject-devel mingw-w64-x86_64-gst-python mingw-w64-x86_64-gst-plugins-good mingw-w64-x86_64-gst-plugins-bad mingw-w64-x86_64-gst-plugins-ugly mingw-w64-x86_64-gst-plugins-base mingw-w64-x86_64-gst-libav mingw-w64-x86_64-python3-matplotlib mingw-w64-x86_64-python3-scipy

# Fetch python depends from the PIP
pip3 install peewee

# Fetch staej from the git repository
git clone https://github.com/DAud-IcI/staej.git
```

## Configuration & Execution

Click [here](https://github.com/DAud-IcI/staej/wiki/Configure-and-Run-staej-on-UNIX-like-Systems) to continue with setting up and running staej!