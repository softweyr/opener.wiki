Welcome to the opener wiki!

This is a simple program that uses a relay board connected to DIO pins 20 and 21 (plus Vcc and ground) on a Raspberry Pi (B+, at least originally) running FreeBSD-11.  I want to be able to use my mobile phone as a garage door opener, so the idea is to morph this into something generally useful for that purpose.

The initial hack is pretty simplistic.  It's a Poco web app, because I know how to build those, that interprets an http GET request to figure out whether to push button "0" or "1".  This is a precursor to doing something a bit more sophisticated and useful, you have to start somewhere.