---
title: '[NixOS] Raspberry Pi で再現可能なサーバーを作ってみたい'
tags:
  - 'Nix'
  - 'NixOS'
  - 'RaspberryPi'
  - 'サーバー'
  - '開発環境'
private: true
updated_at: ''
id: null
organization_url_name: null
slide: false
ignorePublish: false
---

[Raspberry Pi Advent Calendar 2026](https://qiita.com/advent-calendar/2026/raspberrypi) 5日目の記事です。

(元々6月に作り始めた記事かつ、アドベントカレンダーも2日ほど遅刻しました…。すいません!!)

## TL;DR

1. NixOS のダウンロードと書き込み準備
1. ラズパイ実機に NixOS をインストール
1. NixOS にてユーザーや SSH 設定、メイン PC から SSH 接続

## はじめに

Nix に興味を持ったので、NixOS を使ってみた記録と感想です。

今回のメイン目的は、Nix を触ってみてどういう技術か体験してみたい、というのと、Raspberry Pi 上で Nix を動かしてみるとどうか、という検証となっています。

(本記事では NixOS のインストールと SSH 接続まで行います。Web サーバー、Samba などのアプリケーション設定や、外部公開は行いません)

## 準備

今回は、仮想環境ではなく、物理的なハードウェアにインストールして利用してみます。[^phy]

[^phy]: 本記事では触れませんが、将来的にネットワーク系も設定も試してみたいので

今回用意したハードウェアは以下のとおりです:

- サーバー用: Raspberry Pi 3 Model B+
  - MicroSD 16GB
  - MicroSD → SD 変換
  - 電源
  - イーサネット (有線LAN)
- 液晶1台: 初期セットアップ用
- キーボード: 初期セットアップ用
- メイン PC: SSH 設定後の操作用

Raspberry Pi だったら、バージョンにかかわらず参考になると思います。普通のパソコンに入れる場合は、SD カードではなく USB に書き込むほうが一般的なので、他の資料のほうが参考になるかも知れません。

## インストール

### SD カード用の NixOS をダウンロード

SD カード用・ARM64 用をダウンロードします。

<!-- ここのスクリーンショットは後に撮影したので、実際にインストールした NixOS のバージョンとはわずかに異なります。が、ほとんど影響はないはずです。 -->

#### 1. 配布サイトにアクセス

まずは以下のリンクを開きます。

https://hydra.nixos.org/job/nixos/unstable/nixos.sd_image.aarch64-linux

![画像_2026-06-15_173100025.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/19c0a977-fc82-44cd-b75a-4cbde4914bd0.png)

#### 2. 最新の成功ビルドを開く

一番上のチェックがついているものを開きます。

この時は、上から2番目でした。(一番上は中断しており、ダウンロードできません)

![画像_2026-06-15_173252630.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/0b9c0f0f-d1cf-4644-8e66-bac5fbc26639.png)

#### 3. ダウンロード

最後に中央のリンクを選択すると、ダウンロードが開始します。4GB 程度あり、時間がかかるのでゆっくり待ちましょう。

![image.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/12c1bb32-51b4-4adc-ad7f-6578252509ba.png)

### Rasberry Pi Writer を準備

続いて、Raspberry Pi に書き込むツールを用意します。

https://www.raspberrypi.com/software/

Raspberry Pi Imager を利用します。ウェブサイトから、アプリケーションをインストールしてください。(インストールは簡単なので説明を省略)

### NixOS を SD カードに書き込む

#### バージョン選択

Raspberry Pi Imager を開くと、以下の画面が表示されます。

![スクリーンショット 2026-06-06 133106.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/7b6a5a2e-b2ea-4e60-8efd-4a09fd5fd45c.png)

利用するバージョンを選択してください。今回は Raspberry Pi 3 です。

#### OS 選択

続いて、OS 選択画面です。

![スクリーンショット 2026-06-06 133128.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/ca130f49-3071-4bc4-88b4-6a51e5dd8231.png)

一般的に利用される Raspberry Pi OS を利用する場合は、それを選択します。

![スクリーンショット 2026-06-06 133143.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/be2c3678-11c6-4598-b162-1c04c1c4d312.png)

が、今回は Nix OS を入れたいので、下にスクロールし、カスタムイメージを選択します。フォルダーが表示されるので、先程インストールした Nix OS を選択してください。

#### ストレージ選択

![スクリーンショット 2026-06-06 133158.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/67aee880-da9f-4cd6-8acf-3d018201b279.png)

書き込み先を選択してください。書き込みを行うと、データが消えるので、間違えないように!

#### 確認画面

![スクリーンショット 2026-06-06 133202.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/742e4d2e-10ef-4f48-9803-656834be88a2.png)

間違いないか確認し、<kbd>Write</kbd> を教えてください。

![スクリーンショット 2026-06-06 133207.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/0f98d6b0-c897-441f-a5a3-daeb1e2d3f2d.png)

大丈夫でしたら、<kbd>I understand, erase and write</kbd> で。

#### 書き込み中

![スクリーンショット 2026-06-06 133220.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/2ede8de5-a334-451d-85af-5c0aa574eabc.png)

書き込みが開始します。

#### 書き込み終了

![スクリーンショット 2026-06-06 134927.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/2769460/4f96a587-6908-4f16-b04b-4739c600d329.png)

書き込みが終了しました。<kbd>Finish</kdb> で終了し、SD カードを取り出してください。

### NixOS を Raspberry Pi で起動

SD カードを Raspberry Pi に入れ、電源を差し込むと自動起動します。

なにか表示されますが、キーボードの何か (<kbd>Enter</kbd> とか) を打ち込んだら起動すると思います。[^no-photo] (放置していても自動的に起動されるようです) ログインも自動で行われます。

[^no-photo]: すいません、なんか適当なキーを押したら進んでしまったので、写真取れてません。

これで、Nix OS を使うための準備は終了です。SD カードに書き込むのが少し特殊ですが、USB 書き込みとそれほど変わらない手順なので、経験者は直ぐにできると思います。

## 設定してみる

(今回はお試しなので、IP アドレスの固定を行っていませんが、実際にサーバーとして用いる場合は行うことを強く推奨します)

### (任意) SSH 接続する

SSH 接続して、メインパソコンの方から設定を行います。(直接操作する場合は、この手順は不要です)

まずは、パスワード設定と IP アドレスの確認を行います。

New password と Retype new password で、パスワードを入力します。

```sh
# Raspberry Pi 側
passwd
# New password:
# Retype new password:
# passwd: password updated successfully
```

次に IP アドレスの確認を行います。

```sh
# Raspberry Pi 側
ip add s
# 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
#     link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
#     inet 127.0.0.1/8 scope host lo
#        valid_lft forever preferred_lft forever
#     inet6 ::1/128 scope host noprefixroute
#        valid_lft forever preferred_lft forever
# 2: wlan0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
#     link/ether aa:3e:a5:0b:cf:76 brd ff:ff:ff:ff:ff:ff permaddr b8:27:eb:a5:df:1c
#     altname wlxb827eba5df1c
# 3: enu1u1u1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
#     link/ether b8:27:eb:f0:8a:49 brd ff:ff:ff:ff:ff:ff
#     altname enxb827ebf08a49
#     inet 192.168.11.22/24 brd 192.168.11.255 scope global dynamic noprefixroute enu1u1u1
#        valid_lft 167337sec preferred_lft 167337sec
#     inet6 2408:212:8064:d800:cde2:1cad:820b:848f/64 scope global temporary dynamic
#        valid_lft 7200sec preferred_lft 3600sec
#     inet6 2408:212:8064:d800:d459:c72e:51a5:26a3/64 scope global dynamic mngtmpaddr noprefixroute
#        valid_lft 7200sec preferred_lft 3600sec
#     inet6 fe80::15c6:3ed8:18c8:f856/64 scope link noprefixroute
#        valid_lft forever preferred_lft forever
```

IP は、今回は、`enu1u1u1` (有線接続) が、`192.168.11.22/24` となっているので、その値を覚えておきます。

次に、メインパソコン側で SSH 接続を行います。

```sh
# メインパソコン側
ssh nixos@192.168.11.22
# (nixos@192.168.11.22) Password:
# Last login: <曜日> <月>  <日> <時間> <年> from 192.168.11.7
```

今回は、先程記録した `192.168.11.22` とデフォルトのユーザー名 `nixos` に対して接続します。パスワードは、先程設定したパスワードを入力してください。

### 設定用 Nix ファイルを作成

以下のコマンドを入力し、初期設定のファイルを自動生成します。

```sh
sudo nixos-generate-config
```

終了すると、`/etc/nixos/` ディレクトリ内に、`configuration.nix` と `hardware-configuration.nix` ファイルが生成されます。

```sh
ls /etc/nixos/
# configuration.nix  hardware-configuration.nix
```

### 設定用 Nix ファイルを編集

次に Nix の設定を行います。先ほど生成した `configuration.nix` に変更を加えていきます。

変更内容はそれぞれ行うと良いと思いますが、IP の固定 (今は DHCP で自動的に変わってしまう)、ユーザーとパスワードの設定、必要なツール (`vim`、`git` など) の設定を行うと良いかと思います。

編集は、`vi` と `nano` が規定で入っているようなので、それを用いるのが良いかと思います。または、`nix shell -p vim` のように、一時的に追加して動かすなど。

<details>

<summary>私が設定した内容</summary>

<https://debslink.hatenadiary.jp/entry/20260117/1768615582> の4章以降を強く参考にしています。ネットワークの設定は自分の設定にあったものにしています。

私のデフォルトの IP 設定は `192.168.11.22` だったので、上3桁はそのまま使います。

アドレス設定の下1桁は、DHCP であまり利用されていない、100番以降の番号がいいようです。今回は `234` にしました。接続対象は `enu1u1u1` だったので、それの `ipv4` 設定を指定しています。

```nix
networking.interfaces.enu1u1u1.ipv4.addresses = [{
    address = "192.168.11.234";
    prefixLength = 24;
  }];
```

ゲートウェイや DNS サーバーは、ルーターを指定しました。ルーターは先程の上3桁 + `1` のことが多いようです。(違うこともあるので、コマンドなどで調べると確実です)

```nix
networking.nameservers = [ "192.168.11.1" ];
```

その他も日本語設定など、色々と設定しています。

---

変更前

```nix
# Edit this configuration file to define what should be installed on
# your system. Help is available in the configuration.nix(5) man page, on
# https://search.nixos.org/options and in the NixOS manual (`nixos-help`).

{ config, lib, pkgs, ... }:

{
  imports =
    [ # Include the results of the hardware scan.
      ./hardware-configuration.nix
    ];

  # Use the extlinux boot loader. (NixOS wants to enable GRUB by default)
  boot.loader.grub.enable = false;
  # Enables the generation of /boot/extlinux/extlinux.conf
  boot.loader.generic-extlinux-compatible.enable = true;

  # networking.hostName = "nixos"; # Define your hostname.

  # Configure network connections interactively with nmcli or nmtui.
  networking.networkmanager.enable = true;

  # Set your time zone.
  # time.timeZone = "Europe/Amsterdam";

  # Configure network proxy if necessary
  # networking.proxy.default = "http://user:password@proxy:port/";
  # networking.proxy.noProxy = "127.0.0.1,localhost,internal.domain";

  # Select internationalisation properties.
  # i18n.defaultLocale = "en_US.UTF-8";
  # console = {
  #   font = "Lat2-Terminus16";
  #   keyMap = "us";
  #   useXkbConfig = true; # use xkb.options in tty.
  # };

  # Enable the X11 windowing system.
  # services.xserver.enable = true;




  # Configure keymap in X11
  # services.xserver.xkb.layout = "us";
  # services.xserver.xkb.options = "eurosign:e,caps:escape";

  # Enable CUPS to print documents.
  # services.printing.enable = true;

  # Enable sound.
  # services.pulseaudio.enable = true;
  # OR
  # services.pipewire = {
  #   enable = true;
  #   pulse.enable = true;
  # };

  # Enable touchpad support (enabled default in most desktopManager).
  # services.libinput.enable = true;

  # Define a user account. Don't forget to set a password with ‘passwd’.
  # users.users.alice = {
  #   isNormalUser = true;
  #   extraGroups = [ "wheel" ]; # Enable ‘sudo’ for the user.
  #   packages = with pkgs; [
  #     tree
  #   ];
  # };

  # programs.firefox.enable = true;

  # List packages installed in system profile.
  # You can use https://search.nixos.org/ to find more packages (and options).
  # environment.systemPackages = with pkgs; [
  #   vim # Do not forget to add an editor to edit configuration.nix! The Nano editor is also installed by default.
  #   wget
  # ];

  # Some programs need SUID wrappers, can be configured further or are
  # started in user sessions.
  # programs.mtr.enable = true;
  # programs.gnupg.agent = {
  #   enable = true;
  #   enableSSHSupport = true;
  # };

  # List services that you want to enable:

  # Enable the OpenSSH daemon.
  # services.openssh.enable = true;

  # Open ports in the firewall.
  # networking.firewall.allowedTCPPorts = [ ... ];
  # networking.firewall.allowedUDPPorts = [ ... ];
  # Or disable the firewall altogether.
  # networking.firewall.enable = false;

  # Copy the NixOS configuration file and link it from the resulting system
  # (/run/current-system/configuration.nix). This is useful in case you
  # accidentally delete configuration.nix.
  # system.copySystemConfiguration = true;

  # This option defines the first version of NixOS you have installed on this particular machine,
  # and is used to maintain compatibility with application data (e.g. databases) created on older NixOS versions.
  #
  # Most users should NEVER change this value after the initial install, for any reason,
  # even if you've upgraded your system to a new NixOS release.
  #
  # This value does NOT affect the Nixpkgs version your packages and OS are pulled from,
  # so changing it will NOT upgrade your system - see https://nixos.org/manual/nixos/stable/#sec-upgrading for how
  # to actually do that.
  #
  # This value being lower than the current NixOS release does NOT mean your system is
  # out of date, out of support, or vulnerable.
  #
  # Do NOT change this value unless you have manually inspected all the changes it would make to your configuration,
  # and migrated your data accordingly.
  #
  # For more information, see `man configuration.nix` or https://nixos.org/manual/nixos/stable/options#opt-system.stateVersion .
  system.stateVersion = "26.11"; # Did you read the comment?

}
```

変更後

```nix
# Edit this configuration file to define what should be installed on
# your system. Help is available in the configuration.nix(5) man page, on
# https://search.nixos.org/options and in the NixOS manual (`nixos-help`).

{ config, lib, pkgs, ... }:

{
  imports =
    [ # Include the results of the hardware scan.
      ./hardware-configuration.nix
    ];

  # カーネルパッケージ。カメラ操作などで必要かも? (今回の用途では不要なので、入れてません。パッケージ自体も廃止予定のようなので、別の方法のほうがいいかも?)
  # boot.kernelPackages = pkgs.linuxKernel.packages.linux_rpi3;
  # Use the extlinux boot loader. (NixOS wants to enable GRUB by default)
  boot.loader.grub.enable = false;
  # Enables the generation of /boot/extlinux/extlinux.conf
  boot.loader.generic-extlinux-compatible.enable = true;
  # OS 起動時にリビルドのキャッシュを削除
  boot.tmp.cleanOnBoot = true;
  # Nix の設定を3世代分残す
  boot.loader.systemd-boot.configurationLimit = 3;

  networking.hostName = "lena"; # Define your hostname.
  # 固定IP
  networking.interfaces.enu1u1u1.ipv4.addresses = [{
    address = "192.168.11.234";
    prefixLength = 24;
  }];

  # 固定IP
  networking.defaultGateway = "192.168.11.1";
  networking.nameservers = [ "1.1.1.1" ];
  # networking.nameservers = [ "192.168.11.1" ];
  networking.hosts = {
    "127.0.0.1" = [ "localhost" "localhost.localdomain" ];
    "192.168.11.234" = [ "lena" "lena.local" ];
  };

  # Configure network connections interactively with nmcli or nmtui.
  networking.networkmanager.enable = true;

  # Set your time zone.
  time.timeZone = "Asia/Tokyo";

  # Configure network proxy if necessary
  # networking.proxy.default = "http://user:password@proxy:port/";
  # networking.proxy.noProxy = "127.0.0.1,localhost,internal.domain";

  # Select internationalisation properties.
  i18n.defaultLocale = "en_US.UTF-8";
  console = {
    font = "Lat2-Terminus16";
    keyMap = "jp106";
    # useXkbConfig = true; # use xkb.options in tty.
  };

  # Enable the X11 windowing system.
  # services.xserver.enable = true;




  # Configure keymap in X11
  # services.xserver.xkb.layout = "us";
  # services.xserver.xkb.options = "eurosign:e,caps:escape";

  # Enable CUPS to print documents.
  # services.printing.enable = true;

  # Enable sound.
  # services.pulseaudio.enable = true;
  # OR
  # services.pipewire = {
  #   enable = true;
  #   pulse.enable = true;
  # };

  # Enable touchpad support (enabled default in most desktopManager).
  # services.libinput.enable = true;

  # Define a user account. Don't forget to set a password with ‘passwd’.
  users.users.lena = {
    isNormalUser = true;
    extraGroups = [ "wheel" ]; # Enable ‘sudo’ for the user.
    packages = with pkgs; [
      tree
    ];
  };

  # programs.firefox.enable = true;

  # List packages installed in system profile.
  # You can use https://search.nixos.org/ to find more packages (and options).
  environment.systemPackages = with pkgs; [
    vim # Do not forget to add an editor to edit configuration.nix! The Nano editor is also installed by default.
    wget
    git
    curl
    screenfetch
  ];

  # 非自由ソフトウェアのインストールを許可
  # (商用アプリとかを入れるときに必要。CUI だとあんまり関係ないかも)
  nixpkgs.config.allowUnfree = true;

  # ガベージコレクション (自動的にキャッシュを消す設定)
  nix.gc = {
    automatic = true;
    dates = "weekly";
    options = "--delete-order-than 7d";
  };

  # スワップを設定 (メモリ不足)
  swapDevices = [{
    device = "/var/lib/swapfile";
    size = 2 * 1024; # 2 GB
  }];

  # Some programs need SUID wrappers, can be configured further or are
  # started in user sessions.
  # programs.mtr.enable = true;
  programs.gnupg.agent = {
    enable = true;
    enableSSHSupport = true;
  };

  # List services that you want to enable:

  # Enable the OpenSSH daemon.
  services.openssh.enable = true;
  services.openssh.settings.PermitRootLogin = "no";

  # Open ports in the firewall.
  # networking.firewall.allowedTCPPorts = [ ... ];
  # networking.firewall.allowedUDPPorts = [ ... ];
  # Or disable the firewall altogether.
  # networking.firewall.enable = false;

  # Copy the NixOS configuration file and link it from the resulting system
  # (/run/current-system/configuration.nix). This is useful in case you
  # accidentally delete configuration.nix.
  # system.copySystemConfiguration = true;

  # This option defines the first version of NixOS you have installed on this particular machine,
  # and is used to maintain compatibility with application data (e.g. databases) created on older NixOS versions.
  #
  # Most users should NEVER change this value after the initial install, for any reason,
  # even if you've upgraded your system to a new NixOS release.
  #
  # This value does NOT affect the Nixpkgs version your packages and OS are pulled from,
  # so changing it will NOT upgrade your system - see https://nixos.org/manual/nixos/stable/#sec-upgrading for how
  # to actually do that.
  #
  # This value being lower than the current NixOS release does NOT mean your system is
  # out of date, out of support, or vulnerable.
  #
  # Do NOT change this value unless you have manually inspected all the changes it would make to your configuration,
  # and migrated your data accordingly.
  #
  # For more information, see `man configuration.nix` or https://nixos.org/manual/nixos/stable/options#opt-system.stateVersion .
  system.stateVersion = "26.11"; # Did you read the comment?

}
```

</details>

設定が終了したら、

```sh
sudo nixos-rebuild switch
```

を入力します。[^lack-ram]すると、以下のような表示が続きます。

[^lack-ram]: メモリ不足でクラッシュするので、今回は スワップを 2GB 設定 (コマンドで設定→ Nix ファイルで永続化) と、`-j 1` で並列実行数を絞りました

```sh
# building the system configuration...
# these 125 derivations will be built:
#   /nix/store/pnz2pq6a0qhrwlg32p6hnbdsb8rkjkin-unit-script-network-local-commands-start.drv
#   /nix/store/0d21jqbfz0dfc6fzbfbz6xk9aw4llfdw-unit-network-local-commands.service.drv
#   /nix/store/0nr1l4fl6f6w4yylabhfrng8n67zxx3f-initrd-passwd.drv
#   /nix/store/dngjmlapi5n0xgm549siaz49lyck584h-nuke-refs.drv
#   /nix/store/7fwf8cdnhkjllzvx2djmi93pvsifsa2a-builder.pl.drv
# ...
# Done. The new configuration is /nix/store/0ylga7mwfrm9y7lbh8j3ws00nj8vyfl0-nixos-system-lena-26.11pre1008282.331800de5053
```

最後に `Done.` とでてきたら成功です。

### パスワードの設定

一度 SSH 接続を切断し、Raspberry Pi 側もログアウト、Nix の設定で作成したユーザーと、Root ユーザーのパスワードを設定し直します。

```sh
# メインパソコン側
exit
```

```sh
# Raspberry Pi 側
logout
```

```sh
# Raspberry Pi 側
<コンピュータ名> login: root
# root にパスワードなしで入れるため、パスワード設定をする
passwd

# configulation.nix で設定したユーザーの方にもパスワードを設定する
passwd <ユーザー名>

# 再起動
reboot
```

### メイン PC から SSH 接続する

```sh
# メインパソコン側
ssh <ユーザー名>@<IP アドレス>
# 今回は:
# ssh lena@192.168.11.234
```

## 感想

今回のサーバー構築を通して、Nix の概念や使い方について理解を進めることができたと感じます。

実際に試してみた感想としては、やはり Raspberry Pi 3 ではスペック (主にメモリ、CPU も?) 的に厳しいかな、と感じました。Nix は環境の再構築 (`switch`) の際にかなり処理をする印象で、環境をちょくちょく変更する (パッケージの追加などを頻繁に行う) 場面での利用は難しいと感じました。[^ex-build]Raspberry Pi 3 より新しい機種である、4 や 5 は業務用パソコン並みの性能があるグレードもあるので、そちらでは問題なく動くかもしれません。(未検証)

[^ex-build]: ビルドを外部のコンピュータにして貰う方法もあるようですが、単独で動いてほしいので、今回の用途としては微妙かと思っています

技術としてはかなり有用に思えたので、サブ PC にも導入してみたい気持ちになってきました。時間があったら、試してみたいと思います。

## 今後の展望

今後は、サーバーに機能を持たせてみたいと考えています。(記事にするかは未定です)

具体的には以下の例を考えています。

- ゲームサーバー
- Web サーバー
- ファイルサーバー
- API サーバー
- 家庭内 DNS サーバー

が、使用しているハードウェア (Raspberry Pi 3) のスペック的にできることは少ないかもしれません。(`sudo nixos-rebuild switch` 処理ですらやや重い)

厳しそうだったら、別のパソコンに変えてみたいと思います。[^alt-pc]

[^alt-pc]: 別のパソコンに移行するのも、再現可能性があるので、楽にできそうですね。または、WSL で試してみてもいいかも知れません。

また、VPN を通して外部からのアクセスを可能にしたいと考えています。セキュリティー的に難しそうですが、試してみたいですね。

## 参考

### 記事の参考

- https://debslink.hatenadiary.jp/entry/20260117/1768615582

### 役に立ちそう

- https://mtlynch.io/nixos-pi4/

#### 前作

- https://zenn.dev/lemon73/scraps/421ae9ce9f2241
