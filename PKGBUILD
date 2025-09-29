pkgname=libcdio
pkgver=2.2.0
pkgrel=1
pkgdesc="GNU Compact Disc Input and Control Library"
arch=('x86_64')
url="https://www.gnu.org/software/libcdio/"
license=('GPL-3.0-or-later')
depends=(
    'gcc-libs'
    'glibc'
    'ncurses'
)
makedepends=(
    'git'
    'help2man'
)
source=(git+ssh://git@github.com/libcdio/libcdio#tag=${pkgver})
sha256sums=(795cd28d5a431382e3e55a2037bc69acf9d2bd454a645f336064385807b9a468)

prepare() {
    cd ${pkgname}

    autoreconf -fvi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --disable-cddb
        --enable-cpp-progs
        --enable-maintainer-mode
        --disable-static
        --disable-vcd-info
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} install
}
