pkgname=perl-yaml-tiny
pkgver=1.76
pkgrel=1
pkgdesc="Read/Write YAML files with as little code as possible"
arch=('x86_64')
url='https://search.cpan.org/dist/YAML-Tiny'
license=('GPL-1.0-or-later OR Artistic-1.0-Perl')
depends=('perl')
options=('!emptydirs')
source=(https://search.cpan.org/CPAN/authors/id/E/ET/ETHER/YAML-Tiny-${pkgver}.tar.gz)
sha256sums=(a8d584394cf069bf8f17cba3dd5099003b097fce316c31fb094f1b1c171c08a3)

build() {
    cd YAML-Tiny-${pkgver}

    PERL_MM_USE_DEFAULT=1 perl Makefile.PL

    make
}

package() {
    cd YAML-Tiny-${pkgver}

    make DESTDIR=${pkgdir} install
}
