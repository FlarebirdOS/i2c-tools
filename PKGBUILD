pkgname=i2c-tools
pkgver=4.4
pkgrel=1
pkgdesc="Heterogeneous set of I2C tools for Linux that used to be part of lm-sensors"
arch=('x86_64')
url="https://i2c.wiki.kernel.org/index.php/I2C_Tools"
license=('GPL-2.0-or-later')
depends=('perl')
makedepends=(
    'python-setuptools'
    'python-build'
    'python-installer'
    'python-wheel'
)
source=(https://www.kernel.org/pub/software/utils/i2c-tools/${pkgname}-${pkgver}.tar.xz
    i2c-tools.sysusers
    45-i2c-tools.rules)
sha256sums=(8b15f0a880ab87280c40cfd7235cfff28134bf14d5646c07518b1ff6642a2473
    bf5ee4f9876505628c5ce84e84e918c70d66be70b766d62bb138e294608ffbae
    af9dbdc771023cd04f5b0c638c30356e6a824b32f0c04ea61fe929c71122bccd)

build() {
    cd ${pkgname}-${pkgver}

    make CC="${CHOST}-gcc" EXTRA="eeprog" PREFIX=/usr libdir=/usr/lib64

    cd py-smbus

    python3 -m build -wn  
}

package() {
    cd ${pkgname}-${pkgver}
  
    make EXTRA="eeprog" DESTDIR=${pkgdir} PREFIX=/usr libdir=/usr/lib64 install
  
    cd py-smbus
  
    python3 -m installer --destdir=${pkgdir} dist/*.whl
  
    install -Dm644 ${srcdir}/${pkgname}.sysusers ${pkgdir}/usr/lib/sysusers.d/${pkgname}.conf
    install -Dm644 ${srcdir}/45-i2c-tools.rules ${pkgdir}/usr/lib/udev/rules.d/45-i2c-tools.rules
}
