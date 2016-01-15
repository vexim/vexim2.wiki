This page contains a list of manuals explaining how to configure various daemons (servers) to work with Vexim.

Here is the list of currently available manuals:
* [Courier](./Server-configuration:-Courier)
* Cyrus ([still under `docs/`](../blob/master/docs/clients/cyrus.txt), needs review)
* [Dovecot](./Server-configuration:-Dovecot)
* Exim ([still under `docs/`](../tree/master/docs))

You are very welcome to improve these manuals or add new ones.

### Obsolete manuals
The following manuals under `docs` haven't been revised since about 2003, and refer to software which is very likely obsolete by now. At the time of writing this (January 2016), [tpop3d](http://savannah.nongnu.org/projects/tpop3d/) appears stalled, [Qpopper](ftp://ftp.qualcomm.com/eudora/servers/unix/popper/) is certainly not maintained anymore, and Popper seems to have been (sort of) maintained by the [Heimdal project](http://www.h5l.org/), until it was [dropped in 2014](https://github.com/heimdal/heimdal/commit/e55b0d0ca5038a8101276a593ffbb6be4c27c8d0). We really can't recommend anyone to use this software, so these manuals are candidates for deletion:

* [Popper with MySQL](../blob/master/docs/clients/mysql-popper.conf)
* [Qpopper with MySQL](../blob/master/docs/clients/qpop-mysql.txt)
* [tpop3d](../blob/master/docs/clients/freebsd-tpop3d.txt)

That said, if you are still using any of these packages or you know for a fact that they are maintained, feel free to create a wiki page and share your tips as well.