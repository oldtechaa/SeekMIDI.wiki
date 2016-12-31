Currently, we don't have a streamlined install process. So here's how to install and run the program:

To install, clone master for the latest features, then follow the instructions below:

### How do I get set up? ###

Install dependencies listed below in the format Upstream/Debian/Arch/FreeBSD (may be different on other distributions):

 * [GTK+3/libgtk3-perl/perl-gtk3/p5-Gtk3](https://cpan.metacpan.org/authors/id/X/XA/XAOC/Gtk3-0.030.tar.gz).

 * [Pango/libpango-perl/pango-perl/p5-Pango](https://cpan.metacpan.org/authors/id/X/XA/XAOC/Pango-1.227.tar.gz).

 * [Perl/perl5/perl/perl5](http://www.cpan.org/src/5.0/perl-5.22.2.tar.gz). (This should be included in most distributions.)

The top two dependencies can be downloaded from [CPAN](https://www.cpan.org). MIDI-Perl is now included in the source distribution. Eventually, we may require [Locale::gettext/liblocale-gettext-perl/perl-locale-gettext](http://search.cpan.org/CPAN/authors/id/P/PV/PVANDRY/gettext-1.07.tar.gz).

Once set up, run "perl bin/SeekMIDI.pl" in the folder containing SeekMIDI to run the program.