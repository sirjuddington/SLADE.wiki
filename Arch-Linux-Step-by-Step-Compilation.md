1. Install dependencies.

```bash
pacman -Sy cmake git gcc wxwidgets-gtk3 freeimage sfml fluidsynth ftgl mpg123 bzip2 zlib webkit2gtk
```

2. Clone the repo.

```bash
git clone https://github.com/sirjuddington/SLADE.git ~/SLADE
```

3. Checkout the release tag. In this example, it's `3.3.0`

```bash
cd ~/SLADE
git checkout 3.3.0
```

4. Compile it!

We can start compiling now 🚀

```bash
cd ~/SLADE/dist
cmake ..
make
make install
```
