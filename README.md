# 《天保醫鑑》卷上附《傷寒金匱備驗冊》（伊佐治重光，千葉大學附屬圖書館亥鼻分館，國書 300055495） / Tenpō ikan — A Directory of Physicians in Kyoto and Nearby Towns, with a Manuscript Supplement

伊佐治重光《天保醫鑑》卷上收錄京都、伏見、大津等地的醫師，序署天保十四年（1843）。名簿的上部列科別與職銜，中間的小字記別名、住處、著述等，下部列姓名。千葉大學藏本還附有手寫《傷寒金匱備驗冊》和招募各地醫家刊名的啟事，可用來追查江戶晚期醫師的分布及其書籍流通。

本館本 40 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Tenpō ikan lists physicians in Kyoto, Fushimi, Ōtsu and nearby towns. Isaji Shigemitsu dated the preface 1843. The directory pairs names with fields of practice, appointments, addresses and publications. This Chiba University copy also contains a handwritten supplement and a notice soliciting entries for a broader directory. The layout supports research on medical careers and the circulation of books in late Edo Japan.

All 40 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25430960) · [系列 DOI](https://doi.org/10.5281/zenodo.25430052) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055495) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055495/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055495-tenpo-ikan)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

- 003 至 004 右為序，004 左為卷題及首批醫家。上層、中層小字和下層姓名須合讀。前後欄可能承接同一人的書目，欄數不等於醫師數。
- 006 和 007 為同一開面，近中縫各露出不同部分。閱讀本採 007，逐欄本及原圖索引同時保留兩幅。007 右七「口中科」被夾紙所遮，請對讀 006 右七。
- 026 左起「伏見部」，027 左、028 左依次見洛東大津和江州膳所。029 左為伊佐治氏及其藏著書。030 右題卷上終，左起附冊。038 右六「十棗湯」下未見序數，下一項接九十六。038 左有總計，039 右見刊行啟事及製本所。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。名簿按界欄另起，閱讀本以圓括號合讀小字，保留文內疑讀，重攝僅列一次。030–038 附冊的訓點、旁訓及其疑讀另見逐欄本，閱讀本保留句圈。均照原書，不另加現代句讀。 共 488 個轉錄單位。例「005R01」是第五幅右面第一欄。各面從右向左。PDF 旁列段首欄號，分段只供檢索。原以「｜」標示的雙行小字按右、左順序合讀，置圓括號內。細部請核對逐欄本及原圖。

The directory begins at 004 L. A name can be associated with more than one column of notes. At the gutter a slip covers different text in 006 and 007. Compare the last column on the right in both images. The numbering on 038 skips 95. For the handwritten supplement the reading version omits glosses and return marks but preserves the circles. The manuscript starts on 030 L and the publication notice is on 039 R.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 889 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。獨立於括號外的返點仍在逐欄本，可按欄內字元直接定位。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 191 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 165 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>兩份獨立 AI 讀稿經逐欄回圖裁定，另附校記。姓名、科名和說明按原界欄記錄，並行小字由右至左讀。</p><p>Two independent AI readings were checked against the images with decisions logged. Names, headings and notes follow the original ruled columns. Smaller lines run from right to left.</p>

## Notes

<p>千葉大學藏 81650。第 006、007 幅為同葉不同攝影，逐欄稿各自保留，閱讀本擇一。序年不作附冊抄年。未收錄館藏影像，僅供醫學史研究。</p><p>Shelfmark 81650, source DOI 10.20730/300055495. Frames 006 and 007 are separate photographs of the same opening. Both appear in the column edition and only one in the reading edition. The preface date does not date the manuscript. No scans included. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《天保醫鑑》卷上附《傷寒金匱備驗冊》（伊佐治重光，千葉大學附屬圖書館亥鼻分館，國書 300055495） / Tenpō ikan — A Directory of Physicians in Kyoto and Nearby Towns, with a Manuscript Supplement*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25430960

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055495-tenpo-ikan/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
