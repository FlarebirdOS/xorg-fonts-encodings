pkgname=xorg-fonts-encodings
pkgver=1.1.0
pkgrel=1
pkgdesc="X.org font encoding files"
arch=('x86_64')
url="https://xorg.freedesktop.org/"
license=('LicenseRef-xorg-fonts-encodings')
groups=('xorg-fonts' 'xorg')
makedepends=(
    'meson'
    'xorg-font-util'
    'xorg-mkfontscale'
    'xorg-util-macros'
)
options=('!makeflags')
source=(https://www.x.org/pub/individual/font/encodings-${pkgver}.tar.xz)
sha256sums=(9ff13c621756cfa12e95f32ba48a5b23839e8f577d0048beda66c67dab4de975)

build() {
    cd encodings-${pkgver}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd encodings-${pkgver}

    ${meson_install} ${pkgdir}

    # regenerate encodngs file not to include non-compressed versions
    cd ${pkgdir}/usr/share/fonts/X11/encodings/large
    mkfontscale -b -s -l -n -r -p /usr/share/fonts/X11/encodings/large -e . .

    cd ${pkgdir}/usr/share/fonts/X11/encodings
    mkfontscale -b -s -l -n -r -p /usr/share/fonts/X11/encodings -e . -e large .
}
