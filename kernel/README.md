# Kernel

The kernel is Linux 6.1 from [LibreEcho-Linux-6.1](https://github.com/aslater3/LibreEcho-Linux-6.1)
(commit `23721f56408fb4c4fe1a368abf06caa98edaecfa`) with the douglas port on top, developed on
the `douglas` branch of [bjesus/LibreEcho-Linux-6.1](https://github.com/bjesus/LibreEcho-Linux-6.1).
Releases are tagged `6.1.178-douglasN`; `linux-amazon-douglas` in `pmaports/` builds the tag named
in its APKBUILD.

`0001-douglas-port.patch` is the same series as a mailbox, for review:

```sh
git clone https://github.com/aslater3/LibreEcho-Linux-6.1 && cd LibreEcho-Linux-6.1
git checkout 23721f56408fb4c4fe1a368abf06caa98edaecfa
git am ../0001-douglas-port.patch
```

The kernel config is `pmaports/device/testing/linux-amazon-douglas/config-amazon-douglas.aarch64`.
