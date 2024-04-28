ネットからダウンロードしてきた怪しいソフト(TVerRec)を使うのがためらわれるという方や、万が一にもローカル環境を絶対に壊されたくないという方のために、TVerRecではWindows SandBox上での動作をサポートしています。

* Windowsサンドボックスとは
* TVerRecで構築するWindowsサンドボックス環境
* TVerRecのWindowsサンドボックスでの動作手順

## Windowsサンドボックスとは

Windows10/11のProエディション以上で使える使い捨ての実験環境です。
サンドボックス内で実行されたアプリケーションは、サンドボックスを動作させているPCから切り離されて実行されるため、安心して様々なアプリケーションのテストなどを試すことができます。
他の仮想化ソリューションと違い、Windowsのライセンスを別途用意する必要はありませんが、サンドボックスを閉じると毎回環境が削除されます。

Windowsサンドボックスが使える要件などの詳細は[詳細はこちらを参照](https://learn.microsoft.com/ja-jp/windows/security/application-security/application-isolation/windows-sandbox/windows-sandbox-overview)してください。

## TVerRecで構築するWindowsサンドボックス環境

TVerRecで標準で用意しているWindowsサンドボックスの構成ファイルは以下のようになっています。(内容が古い可能性があるので、最新版は[こちら](https://github.com/dongaba/TVerRec/blob/master/resources/wsb/TVerRec.wsb)をご確認ください)

メモリは2GBの設定、仮想GPUを有効化し、クリップボード同期を設定済みです。
ダウンロード(または `git clone`)したTVerRecのフォルダをサンドボックスのデスクトップ上にマウント共有しており、TVerRecのフォルダ配下のみホストPCと共有された状態です。

メモリは2GBでも十分に動作すると思いますが、必要に応じて変更していただくことも可能です。他のフォルダを追加でサンドボックスと共有することもできます。(例えばダウンロードフォルダなど)

```
<Configuration Name="TVerRec">
  <MemoryInMB>2048</MemoryInMB>
  <vGPU>Enable</vGPU>
  <Networking>Default</Networking>
  <ClipboardRedirection>Default</ClipboardRedirection>
  <MappedFolders>
    <MappedFolder>
      <HostFolder>..\..\</HostFolder>
      <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\TVerRec</SandboxFolder>
    </MappedFolder>
  </MappedFolders>
  <LogonCommand>
    <Command>C:\Users\WDAGUtilityAccount\Desktop\TVerRec\resources\wsb\setup\setup.cmd</Command>
  </LogonCommand>
</Configuration>
```


## TVerRecのWindowsサンドボックスでの動作手順

1. TVerRecフォルダ配下の`resources\wsb`フォルダを開く

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/f78079f4-0669-4588-a42a-b9462cd8eb16)

2. `TVerRec.wsb`を開く

    以下のようなウィンドウが開きます。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/dc3f7fbf-205e-45b3-b662-6292a3b6fff1)

3. サンドボックスの起動完了を待機

    デスクトップに`PowerShellインストール`と`日本語化`のショートカットが出てきたらサンドボックスの起動完了です。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/26023b5f-de3e-48e6-9f9b-422aa3135ace)

4. PowerShellをインストール

    サンドボックス環境はまっさらのWindowsのため、PowerShellCoreがインストールされていません。
    デスクトップ上の`PowerShellインストール`を実行することで、PowerShellCoreをインストールすることができます。(その時点の最新のPowerShellCoreがインストールされます。)
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/2efa7fe7-090d-41aa-9fbb-b2f60da5b32b)

    PowerShellCoreをインストールするためにWinGetを使っています。WindowsサンドボックスにはWinGetがインストールされていないため、まずはWinGetをダウンロードしてインストールします。
    WinGetはダウンロードサイズが300MBほどあるので、ダウンロードするには数分から十数分かかります。
    
    以下のダイアログが出たらPowerShellのインストールが完了した状態です。
    `OK`をクリックするとコマンドプロンプトが閉じ、TVerRecのフォルダが開きます。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/b2f9965f-0936-4ba8-a3d9-4baba660f033)
    
    PowerShellCoreのインストールが完了するまで全体で30分程度かかることもあります。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/a2397430-1d78-46e7-8225-3cd1d020909c)


5. TVerRecの起動

    開いたフォルダの`TVerRec`をダブルクリックして実行します。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/fcf100ce-cd30-4d5e-93e4-3663c415c813)
    
    TVerRecが起動するので、`設定`ボタンをクリックして設定を行います。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/e0df4967-e340-4aad-a735-73616d320675)


    
