pkgname=rebuild-check-hook
pkgver=1.0.0
pkgrel=10
pkgdesc="Pacman hook to consolidate anneal and rebuild-detector outputs and trigger rebuilds"
arch=('any')
url="https://github.com/Vikyek/rebuild-check-hook"
license=('GPL-3.0-only')
depends=('anneal' 'rebuild-detector' 'bash')
install=rebuild-check-hook.install
source=(
    "rebuild-check"
    "rebuild-check.hook"
    "rebuild-check.1"
)
sha256sums=('3f1e4e1fe6e02f42f9cddaa9fdb7ded83ad30526aab9fe138614e530475f2d40'
            'd3e3cef223f8f056aa13d24c77b509111e036f1da57af1ac107583b4c5639da4'
            '2fc2508aab83c7f135cc299ba6068c6f86e3f4b7182f0d590113058b7600aafa')

package() {
    # Install update script
    install -Dm755 "${srcdir}/rebuild-check" "${pkgdir}/usr/bin/rebuild-check"
    install -Dm644 "${srcdir}/rebuild-check.1" "${pkgdir}/usr/share/man/man1/rebuild-check.1"

    # Install pacman hook
    install -Dm644 "${srcdir}/rebuild-check.hook" "${pkgdir}/usr/share/libalpm/hooks/rebuild-check.hook"
}
