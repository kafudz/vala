# Maintainer: kafudz <kafudzsocial@gmail.com>

pkgname=vala-kafudz-git
_pkgname=vala
# Version used by the build, as the git repository has no tags
_basever=0.57.0
pkgver=0.57.0.r0.g9bb3f7b
pkgrel=1
pkgdesc="Compiler for the GObject type system (kafudz fork, git version)"
arch=('x86_64' 'aarch64')
url="https://github.com/kafudz/vala"
license=('LGPL-2.1-or-later')
depends=('gcc' 'glib2' 'glib2-devel' 'glibc' 'graphviz' 'pkgconf')
makedepends=('git' 'vala' 'flex' 'bison' 'gobject-introspection'
             'autoconf' 'autoconf-archive' 'automake' 'libtool' 'make')
optdepends=('gobject-introspection: for vapigen and vala-gen-introspect')
provides=("vala=$_basever" "valadoc=$_basever")
conflicts=('vala' 'valadoc')
source=("$_pkgname::git+$url.git")
sha256sums=('SKIP')

pkgver() {
  cd "$srcdir/$_pkgname"
  printf '%s.r%s.g%s' "$_basever" \
    "$(git rev-list --count HEAD)" "$(git rev-parse --short=7 HEAD)"
}

prepare() {
  cd "$srcdir/$_pkgname"
  # Without this the version would be "UNKNOWN"
  echo "$_basever" > .tarball-version
}

build() {
  cd "$srcdir/$_pkgname"
  NOCONFIGURE=1 ./autogen.sh
  ./configure \
    --prefix=/usr \
    --sysconfdir=/etc
  make
}

package() {
  cd "$srcdir/$_pkgname"
  make DESTDIR="$pkgdir" install
}
