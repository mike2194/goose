# Metadata; be sure to set this to reasonable values to not confuse your
# package manager or cause name conflicts with the repositories.
pkgname="codename-goose-desktop"
pkgver="%%PKGVER%%"
pkgrel="1"
pkgdesc="Short description of rpm package"
arch=("x86_64")

source=("https://github.com/block/goose/releases/download/v${pkgver}/Goose-${pkgver}-1.${arch}.rpm")

sha256sums=("%%SHA256SUM%%")

package() {
  # Copy all directories from $srcdir into $pkgdir. $srcdir will already have
  # been populated with the contents of package.rpm, but it also contains a
  # symlink to it, which we don't want to copy; anything in $pkgdir after this
  # command will be installed to your root directory.
  find $srcdir/ -mindepth 1 -maxdepth 1 -type d | xargs cp -r -t "$pkgdir"
}



