pkgname=dbus-glib
pkgver=0.114
pkgrel=1
pkgdesc='GLib bindings for D-Bus (deprecated)'
arch=('x86_64')
url='https://www.freedesktop.org/wiki/Software/dbus/'
license=('AFL-2.1 OR GPL-2.0-or-later')
depends=(
    'dbus'
    'expat'
    'glib2'
    'glibc'
)
makedepends=(
    'git'
    'glib2-devel'
    'gtk-doc'
)
source=(git+https://gitlab.freedesktop.org/dbus/dbus-glib.git#tag=${pkgname}-${pkgver}
    dbus-glib-bash-completion.patch)
sha256sums=(b613546d2bfbeb21cbacc11c536e17afa01b69c2a8353ccc8eb3910dad9095ca
    edbdd4fb5fce358b427da1a1c68347ce09ca444da6ac67ff1fcd6cc67fc92f99)

prepare() {
    cd ${pkgname}

    # Fix bash completion
    # https://gitlab.freedesktop.org/dbus/dbus-glib/-/merge_requests/5
    git apply -3 ${srcdir}/dbus-glib-bash-completion.patch

    autoreconf -fi
}

build() {
    cd ${pkgname}

    local configure_args=(
        --sysconfdir=/etc
        --localstatedir=/var
        --enable-gtk-doc
        --enable-tests
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}

    make DESTDIR=${pkgdir} completiondir='$(datadir)/bash-completion/completions' install

    mv ${pkgdir}/usr/share/bash-completion/completions/{dbus-bash-completion.sh,dbus-send}
}
