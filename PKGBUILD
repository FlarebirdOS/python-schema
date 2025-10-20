pkgname=python-schema
pkgver=0.7.8
pkgrel=2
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
sha256sums=(fa2286808bbc9c7015ad0e0253822a3a2e77792f868ab8aefc4afbbc07bc2732)

build() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
