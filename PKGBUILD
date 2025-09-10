pkgname=python-pyproject-metadata
pkgver=0.9.1
pkgrel=1
pkgdesc="PEP 621 metadata parsing"
arch=('x86_64')
url="https://github.com/pypa/python-pyproject-metadata"
license=('MIT')
depends=(
    'python'
    'python-packaging'
)
makedepends=(
    'python-build'
    'python-flit-core'
    'python-installer'
)
source=(https://github.com/pypa/python-pyproject-metadata/archive/${pkgver}/${pkgname#*-}-${pkgver}.tar.gz)
sha256sums=(95213045cf74cb32642034ccb4b3223c2a4337fa675fa886cbd48be6780241c7)

build() {
    cd  ${pkgname#*-}-${pkgver}

    python3 -m build --wheel --no-isolation
}

package() {
    cd  ${pkgname#*-}-${pkgver}

    python3 -m installer -d ${pkgdir} dist/*.whl
}
