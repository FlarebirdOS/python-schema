pkgname=python-schema
pkgver=0.7.7
pkgrel=1
pkgdesc="Schema validation just got Pythonic"
arch=('x86_64')
url="https://github.com/keleshev/schema"
license=('MIT')
depends=('python')
makedepends=(
    'python-build'
    'python-installer'
    'python-setuptools'
    'python-wheel'
)
source=(https://github.com/keleshev/schema/archive/v${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(5c2fbedb393646aaaaee5dd3098810418a2ed0d7a70294102196a4f6b8e07801)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
