# Windows

The platform is primarily developed from a linux guest, but there should be nothing preventing development on Windows.  There are a few gotchas and common errors related to the underlying tools like [Vagrant](https://www.vagrantup.com/), but once you have those components working it should be a smooth process.

## Errors

- `The box 'picoCTF/shell-base' could not be found or could not be accessed in the remote catalog.`
    - Experienced on Windows 10
    - Related to [Vagrant Issue #6754](https://github.com/mitchellh/vagrant/issues/6754)
    - Tested solution. Install [Microsoft Visual C++ 2010 SP1 Redistributable Package (x86)](https://www.microsoft.com/en-us/download/confirmation.aspx?id=8328)