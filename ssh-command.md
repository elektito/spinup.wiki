## General Usage

    spinup ssh [identifier]

`identifier` is a machine identifier. It is only mandatory when there are more than one machine in the current directory. Machines can be explicitly assigned identifiers with descriptors of the `:id` form. It is also possible to use one-based indices instead of identifiers.

## Sample Usage

This will ssh into the only machine in the current directory:

    spinup ssh

The following has the same effect:

    spinup ssh 1

If there are two machines `foo` and `bar` in the current directory, the following commands can be used:

    spinup ssh foo
    spinup ssh bar
    spinup ssh 1
    spinup ssh 2
