ABHプラグインは、IonTorrentのTorrentSuite上で動作するジェノタイピングのためのプラグインです。

# 1. インストールの仕方

## プラグインのダウンロード
 
ABHプラグインは圧縮ファイル(zip形式)で、Githubの最新のCodeページからダウンロードすることができます。  
インストールに必要なファイルは、IonBreeders_ABH.zipです。  

1. [ABHプラグイン](https://github.com/DEMETER298/IonBreeders_ABH)のページの右上にある **`Clone or download`** をクリックして、 **`Download ZIP`** を選択することで、自分のPCにzipアーカイブをダウンロードすることができます。
<kbd><img src="https://user-images.githubusercontent.com/40309394/66794248-b7f66d00-ef3b-11e9-9fee-8f30137739be.png"/></kbd>
2. ダウンロードしたIonBreeders_ABH-master.zipファイルを解凍することで、IonBreeders_ABH-masterというフォルダができます。


## インストール

ダウンロードしたzipファイルを指定することで、Torrentブラウザのプラグインページからインストールすることができます。

Torrentブラウザからプラグインを自動でインストールするステップを以下に示します。


1.	Torrent Browserの右上にある歯車をクリックしてください

![1](https://user-images.githubusercontent.com/40309394/54818632-14aee380-4cdd-11e9-845c-7c7d8ac95a1f.png)
  
2.	Pluginタブの中にある **`Install or Upgrade Plugin`** ボタンをクリックしてください

![2](https://user-images.githubusercontent.com/40309394/54819228-8fc4c980-4cde-11e9-92ba-1d4b64e70e64.png) 

3.	 **`Install or Upgrade Plugin`** タブ内のSelect FileをクリックしてダウンロードしたIonBreeders_ABH-masterフォルダ内にあるIonBreeders_ABH.zipファイルを指定し **`Upload and Install`**をクリックしてください。
 
![3](https://user-images.githubusercontent.com/40309394/54819317-e29e8100-4cde-11e9-91a8-3873b1263a93.png)



# 2. プラグインマニュアル

### ABH プラグイン

### 2-1 機能

(1) 指定したサンプルの遺伝子型を出力します。1ランのシーケンス結果からサンプルを選ぶことが可能です。

(2) 両親の遺伝子型を入力することで、父親由来のホモ型 (A), 母親由来のホモ型 (B), ヘテロ型 (H),　欠測もしくはリードが無いもしくはリード数不足 (-)として結果を出力することができます.

(3) 参照配列の遺伝子型との違いを、参照配列のホモ型 (Absent もしくは A),　多型のホモ型 (Homozygous もしくは B), ヘテロ型 (Heterozygous もしくは H), 欠測もしくはリードが無いもしくはリード数不足 (NoCall もしくは -)として結果を出力することができます.

(4) 遺伝子型ファイルのフォーマット変換: 以下の種類の形式に対応しています。

1. バーコードとサンプル名の対応(Excelで開くことができます）

2. マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）

3. マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）

4. R/qtlで読み込むことのできる形式のcsvファイルを出力します。 

### 2-2 入力ファイル
以下に示すように、タブ区切りのテキスト形式で遺伝子型情報(マーカー情報)を準備してください。遺伝子型情報の多型は、多型検出プラグイン(VariantCallerプラグイン)で使用したHotSpotファイル(.vcf)に指定された多型情報（染色体番号および位置情報）と一致している必要があります。

染色体もしくはScaffold番号、物理位置、任意のマーカー名、リファレンスの塩基、母親もしくは父親の塩基配列を,区切り(csvフォーマット)で以下のように作成します。

＊母親および父親(もしくはParent1および2)で指定するマーカーは、Hotspotファイルで指定されたマーカーである必要があります。  
重複したマーカー名がないか確認してください。同じマーカー名があると、Imputationプラグインで正常な処理ができません。

![genotype_mother](https://user-images.githubusercontent.com/40309394/54862344-d406a700-4d7c-11e9-9f5a-72aaae15a94b.png) 母親の遺伝子型ファイルの例 (mother_input.txt)

![genotype_father](https://user-images.githubusercontent.com/40309394/54862345-d6690100-4d7c-11e9-9f32-83b076fd7dd9.png) 父親の遺伝子型ファイルの例 (father_input.txt)

VariantCallerプラグインで指定するHotspotファイルは、染色体もしくはScaffold番号、物理位置、任意のマーカー名、リファレンスの塩基、変異型の塩基をタブ区切りで以下のように作成します。同じポジションに複数の変異がある場合（多塩基置換:MNP)は、マーカー名が重複しないように複数の行に分けて多型を記載してください。

![hotspot_example](https://user-images.githubusercontent.com/40309394/54862343-d10bb680-4d7c-11e9-95ab-408985079718.png)
VariantCallerプラグインで指定したHospotファイルの例 (Hotspot.vcf)


 #### Example:  
![Github_parentalgenotype_hotspot](https://user-images.githubusercontent.com/40309394/65664271-f5ba5100-e073-11e9-990c-d37ff6cd4e1d.png)  
These files are the data used in the following paper:  

Targeted sequencing of polymorphic sites and construction of genetic linkage map using AmpliSeq technology.  
Eri Ogiso-Tanaka, Fumio Taguchi-Shiobara, Akito Kaga, Makita Hajika and Masao Ishimoto.  
Breeding Science (in submitted)  



### 2-1-3 IonBreeders ABHプラグインの実行

(1) あらかじめVairantCallerプラグインを用いて、ターゲットとなる多型サイト（HotSpotで指定）の多型解析を実行します。

(2) VariantCallerプラグインの実行が完了したら、解析結果に表示されるシリアル番号を記録してください.

　　　　<img src="https://user-images.githubusercontent.com/40309394/65664999-7af23580-e075-11e9-8291-867d46cb7f4f.png" width="350">  
 
(3)  Torrentブラウザの上部にある`Select Plugins To Run` ボタンをクリックしてください。

　　　　<img src="https://user-images.githubusercontent.com/40309394/54862396-68710980-4d7d-11e9-8b1c-60a429933818.png" width="450">  

(4) プラグインのリストから `IonBreeders_ABH`を選んでクリックしてください。


(5) プラグインの右上にある言語選択で**`Japanese`**を選び日本語表示にし、解析画面から以下の項目を設定してください

![ABH_screen](https://user-images.githubusercontent.com/40309394/65666640-091beb00-e079-11e9-9008-fc4b911c7389.png)  
入力した親の遺伝子型のファイルサイズが大きい場合エラーが出る場合があります(約2Mb以上)。その時は、染色体を指定を指定して、解析対象となる領域を減らしてください。
  
`サンプル`:VariantCaller(シリアル番号により指定した結果)で解析したサンプル名とバーコード名が表示されます。

`選択済`: 遺伝子型を出力したいサンプルをSamplesから選び`add sample`ボタンをクリックすることで指定します。

`VariantCaller ID`: 遺伝子型を出力したいVariantCallerプラグインによる多型解析結果のシリアル番号を入力します。シリアル番号については(2)を参照のこと。

`親のジェノタイプ入力なし`: 両親の遺伝子型の情報が無い場合や、参照配列との比較を目的とする場合に指定することで、参照配列を元に遺伝子型を出力します。

`Select parent 1 (A) genotype file (csv)`: 交配親P1の遺伝子型ファイルを指定します。P1型をAとして出力します。

`Select parent 2 (B) genotype file (csv)`: 交配親P2の遺伝子型ファイルを指定します。P2型をBとして出力します。

`出力ファイルの先頭に文字列を付加`: 出力するファイルの名前を指定します。



(6) 出力ファイルの内容
実行が完了すると、以下の項目が画面に出力されます。

#### 6-1 両親の遺伝子型を入力した場合には以下のように出力されます

![ABHoutput_withParent](https://user-images.githubusercontent.com/40309394/65670039-8d716c80-e07f-11e9-98f1-6e9516a6d3c7.png)

`list of barcode/sample used` : バーコードとサンプル名の対応(Excelで開くことができます）

`list of markers with region names:` マーカー名とアンプリコン名(VariantCallerによる多型解析でアンプリコンのターゲットを.bedで指定した場合のみ表示されます)の対応表。アンプリコンのターゲットが指定されていない場合、アンプリコン名はN/Aとなります。

`ABH (markers in rows/samples in columns)`: マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）  
<img src="https://user-images.githubusercontent.com/40309394/65671363-11c4ef00-e082-11e9-81e8-bea799be892d.png" width="800">  

`ABH (marker in column/sample in row)`: マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）  
<img src="https://user-images.githubusercontent.com/40309394/65672687-67020000-e084-11e9-9f2c-c3b12583ac59.png" width="800">  
 
`ABH (R/qtl)`: R/qtlの入力形式のcsvファイルを出力します。 サンプル名は元のサンプル名の固有の数値部分のみで出力されます。  
<img src="https://user-images.githubusercontent.com/40309394/65671484-4d5fb900-e082-11e9-9b82-8caf8e2905c5.png" width="650">   




#### 6-2 参照ゲノム配列を元に遺伝子型を変換する場合、以下のような出力となります。 
 
![output_abh_NoParent](https://user-images.githubusercontent.com/40309394/65672964-e5f73880-e084-11e9-9fb7-0a82e208c1ac.png)

`list of barcode/sample used` : バーコードとサンプル名の対応(Excelで開くことができます）

`ABH (markers in rows/samples in columns)`: マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）

`ABH (markers in columns/samples in rows)`: マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）

![noParent_output](https://user-images.githubusercontent.com/40309394/65673657-2c996280-e086-11e9-9beb-b1a4245c6262.png)

遺伝子型が参照配列と同じでホモ型 (Absent), ホモ多型(Homozygous), ヘテロ型(Heterozygous), and 欠失 (Nocall)として出力されます。

＊同じ位置に複数の多型が検出されることがありますが、偽のMNPは多型の判定が難しいサイトでよく見られるため、多型の判断が難しいサイトについてはIGVによる目視チェックをおすすめします。  

以下のような場合、一つのマーカーに統一されます。
* Hotspot site (マーカー名と物理位置は違うが、多型サイトは同じ場合)  
Chr01 3405219 Chr01_3405219_AT_AA  
Chr01 3405220 Chr01_3405220_T_A  

* ABHプラグインの出力では、1箇所の多型サイトに集約されマーカー名はマージされた名前となります。
Chr01 3405220	  Chr01_3405219_AT_AA_Chr01_3405220_T_A  

**欠測値**  
NoCall_0 はそのサイトにリードがマップされていないことを示しています。  
NoCall_X はX本のリードがマップされていますが、多型が検出されていないことを示しています。多型検出のパラメーターで多型検出に必要なリード数を10とした場合。10未満のリード数では多型は検出されません。また多型検出が難しい場合（ホモポリマーなど）はリード数が十分あってもNoCallになる場合があります。
 


# バージョン情報
Version 1.0


# 問い合わせ先
小木曽映里　博士(理学)  

demeter@affrc.go.jp 

305-8518 茨城県つくば市観音台2-1-2 

農業・食品産業技術総合研究機構次世代作物開発研究センター



# 使用許諾
IonBreedersソフトウェアの利用は、非商用に限ります。
1. 研究目的での使用は無料で利用可能です。
2. IonBreedersの著作権は国立研究開発法人農業・食品産業技術総合研究機構(NARO)に帰属します。
3. 利用者は、本ソフトウェアを商用以外の目的で改変できるものとします。
4. 改変したソフトウェアは Web サイト等、公衆が視認できる媒体にて公開するものとします。
5. 改変したソフトウェアの改変部分に関しては、改変した利用者がその該当部分の著作権を保持します。該当箇所が分かるよう、ソースコードにその旨を記載することとします。
6. IonBreedersの販売、貸与、ライセンスの再利用、事業目的などへの利用はできません。商業利用のためには商業利用の許可が必要です。
7. NAROは、IonBreedersのダウンロードおよび使用によって直接的または間接的に引き起こされた、または引き起こされたと考えられるいかなる損害または損失についても責任を負いません。
8. IonBreedersは変更または事前通知なしに配布が取り消される可能性があります。IonBreedersを使用して得られた結果が学術誌等に使用されている場合は、IonBreedersの論文を引用してください。


（C）2019年 国立研究開発法人農業・食品産業技術総合研究機構(NARO)が著作権を有しています

# こちらを引用してください
Ogiso-Tanaka E, Yabe S and Tanaka T (2019)

**IonBreeders: semi-automated bioinformatics plugins toward genomics-assisted breeding.**

