VMWare上でVagrant起動して以下のようなエラーになった場合

> $ vagrant up
> Bringing machine 'default' up with 'virtualbox' provider...
> ==> default: Clearing any previously set network interfaces...
> There was an error while executing `VBoxManage`, a CLI used by Vagrant
> for controlling VirtualBox. The command and stderr is shown below.
> Command: ["hostonlyif", "create"]
> Stderr: 0%...
> Progress state: E_FAIL
> VBoxManage.exe: error: Failed to create the host-only adapter
> VBoxManage.exe: error: Code E_FAIL (0x80004005) - Unspecified error (extended in
> fo not available)
> VBoxManage.exe: error: Context: "enum RTEXITCODE __cdecl handleCreate(struct Han
> dlerArg *)" at line 70 of file VBoxManageHostonly.cpp

CPUの仮想設定を見直してみる
![](https://www.dropbox.com/s/9e8jqqap7h66ht7/vagrant_error01.png?dl=0)
![スクショ](https://www.dropbox.com/s/9e8jqqap7h66ht7/vagrant_error01.png?dl=0)
![](https://www.dropbox.com/s/9e8jqqap7h66ht7/vagrant_error01.png?dl=0)
