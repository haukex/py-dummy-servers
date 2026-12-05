Dummy Servers for Testing
=========================

This package provides some simple mock servers that can be used in tests.
This documentation is a bit sparse; please see the code for details.
Docker is required, except for the SMTP and HTTP servers.

You can include this library in your `requirements.txt` as follows:
```
dummy-servers@git+https://github.com/haukex/py-dummy-servers.git@v0.4.1
```

And to get the `python-ldap` dependency on Windows, you will have to specify
`--find-links` to `pip` - see [pyproject.toml](./pyproject.toml)
and the [Makefile](./Makefile).


<!-- spell: ignore pyproject -->

Author, Copyright, and License
------------------------------

Copyright (c) 2025-2026 Hauke Daempfling (haukex@zero-g.net)
at the Leibniz Institute of Freshwater Ecology and Inland Fisheries (IGB),
Berlin, Germany, <https://www.igb-berlin.de/>.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Lesser General Public License as
published by the Free Software Foundation, either version 3 of
the License, or (at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU Lesser General Public License for more details.

You should have received a copy of the GNU Lesser General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
