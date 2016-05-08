Currently, we don't have a streamlined install process. So here's how to install and run the program:

To install, [download](https://github.com/oldtechaa/SeekMIDI/releases) the zip, then follow the instructions below:

### How do I get set up? ###

Install dependencies listed below in the format Upstream/Debian/Arch (may be different on other distributions):

 * [Gtk2/libgtk2-perl/gtk2-perl](http://search.cpan.org/CPAN/authors/id/X/XA/XAOC/Gtk2-1.2498.tar.gz).

 * [Cairo/libcairo-perl/cairo-perl](https://cpan.metacpan.org/authors/id/X/XA/XAOC/Cairo-1.106.tar.gz).

 * [Pango/libpango-perl/pango-perl](https://cpan.metacpan.org/authors/id/X/XA/XAOC/Pango-1.227.tar.gz).

 * [Perl/perl5/perl](http://www.cpan.org/src/5.0/perl-5.22.2.tar.gz). (This should be included in most distributions.)

The top three dependencies can be downloaded from [CPAN](https://www.cpan.org). MIDI-Perl is now included in the source distribution. Eventually, we may require [Locale::gettext/liblocale-gettext-perl/perl-locale-gettext](http://search.cpan.org/CPAN/authors/id/P/PV/PVANDRY/gettext-1.07.tar.gz).

Once set up, run "perl SeekMIDI.pl" in the folder containing SeekMIDI to run the program.