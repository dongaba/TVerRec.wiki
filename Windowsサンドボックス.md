ネットからダウンロードしてきた怪しいソフト(TVerRec)を使うのがためらわれるという方や、万が一にもローカル環境を絶対に壊されたくないという方のために、TVerRecではWindows SandBox上での動作をサポートしています。

* Windowsサンドボックスとは
* TVerRecで構築するWindowsサンドボックス環境
* TVerRecのWindowsサンドボックスでの動作手順
* Windowsサンドボックスの日本語化

## Windowsサンドボックスとは

Windows10/11のProエディション以上で使える使い捨ての実験環境です。
サンドボックス内で実行されたアプリケーションは、サンドボックスを動作させているPC(ホストPC)から切り離されて実行されるため、安心して様々なアプリケーションのテストなどを試すことができます。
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

    `TVerRec.wsb`を開く際に以下のようなダイアログが出る場合は、ダウンロードしたzipファイルの設定を変更したうえで再度zipファイルを展開する必要があります。
    (これをやらないと手順の3番目以降が実行できません)

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/9b3de101-81c7-4c80-a349-ff6c401ca846)

    ダウンロードしたzipファイルを右クリックし`プロパティ`をクリックすると、以下のようなダイアログが表示されます。
    表示されたダイアログの一番下にあるチェックボックス(`セキュリティ:`欄の`許可する(K)`)にチェックを入れて`OK`をクリックしてください。
    その後、再度zipを展開して手順の1番目からやり直してください。

    ![image](https://github.com/dongaba/TVerRec/assets/83079591/1301968e-f5f0-46c9-9c59-9e5d30f6ae31)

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

    開いたフォルダの`TVerRec`をダブルクリックして実行します。以降の操作はホストPC上でのTVeRecと同様です。
    ![image](https://github.com/dongaba/TVerRec/assets/83079591/fcf100ce-cd30-4d5e-93e4-3663c415c813)

    ただし、デスクトップ上の`TVerRec`フォルダ以外はホストPCとは共有されていませんので、ダウンロード後の動画をホストPCに移動するには`TVerRec`フォルダ配下を使用するか、別のフォルダ共有を構成ファイルに追加してください。
    例として、ホストPCの`D:\download`をサンドボックスのデスクトップ上の`download`フォルダにマッピングするには以下のように構成ファイルを変更します、

    ```
      <MappedFolders>
        <MappedFolder>
          <HostFolder>..\..\</HostFolder>
          <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\TVerRec</SandboxFolder>
        </MappedFolder>
        <MappedFolder>
          <HostFolder>D:\download</HostFolder>
          <SandboxFolder>C:\Users\WDAGUtilityAccount\Desktop\download</SandboxFolder>
        </MappedFolder>
      </MappedFolders>
    ```

## Windowsサンドボックスの日本語化

Windowsサンドボックスは、Windows10や一部の古いWindows11上ではホストOSの言語設定に関わらず英語で起動します。
Windows10/11でサンドボックスを日本語化するにはデスクトップ上の`日本語化`をダブルクリックしてください。
日本語化設定をした後にはWindowsサンドボックスを再起動する必要があります。(一部の古いWindows10では再起動時に設定がリセットされ本手順では日本語化できないことがあります。)
以下のようにダイアログが表示されますので、`OK`を押してサンドボックスを再起動してください。
![image](https://github.com/dongaba/TVerRec/assets/83079591/3b5bf9a5-53ac-4c0c-8e1c-f67d89164728)

再起動後には以下のようにサンドボックスが日本語化されます。(違いがわかりにくいですが、検索ボックスが日本語になっています)
![image](https://github.com/dongaba/TVerRec/assets/83079591/d284076d-7d4c-47c8-adf0-c8370c17f052)
