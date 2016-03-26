Currently, we don't have a streamlined install process. So here's how to install and run the program:

To install, [download](https://github.com/oldtechaa/SeekMIDI/releases) the zip, then follow the instructions below:

### How do I get set up? ###

Install dependencies listed below in the format Upstream/Debian/Arch (may be different on other distributions):

 * [MIDI-Perl/libmidi-perl/perl-midi-perl](http://search.cpan.org/CPAN/authors/id/C/CO/CONKLIN/MIDI-Perl-0.83.tar.gz). (This module is not in the majority of Linux distributions.)

 * [Gtk2-Perl/libgtk2-perl/gtk2-perl](http://search.cpan.org/CPAN/authors/id/X/XA/XAOC/Gtk2-1.2498.tar.gz).

 * [Cairo-Perl/libcairo-perl/cairo-perl](http://search.cpan.org/CPAN/authors/id/X/XA/XAOC/Gtk2-1.2498.tar.gz). (Included with Gtk2-Perl sources.)

 * [Perl/perl5/perl](www.perl.org). (This should be included in most distributions.)

The top two dependencies can be downloaded from [CPAN](www.cpan.org). Cairo is included in Gtk2-Perl. Eventually, we will require [Locale::gettext/liblocale-gettext-perl/perl-locale-gettext](http://search.cpan.org/CPAN/authors/id/P/PV/PVANDRY/gettext-1.07.tar.gz).

Once set up, run "perl SeekMIDI.pl" in the folder containing SeekMIDI to run the program.