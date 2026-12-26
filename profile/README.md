# MT-Script | Scientific Publishing Tools

**Equation workflows for scientific books, journals and textbooks.**

**English** · [Русский](https://github.com/mt-script/.github/blob/main/profile/README.ru.md)

[Website](https://mtscript.ru) · [YouTube](https://www.youtube.com/@mt-script) · [Contact](mailto:mvlad48@gmail.com)

We develop Windows tools for working with mathematical equations, fonts and scientific documents across **Microsoft Word, desktop MathType, Adobe InDesign and LaTeX**. The tools help editors and typesetters prepare manuscripts, keep equations editable and reduce repetitive work during production.

## Choose a tool for your task

| Your task | Tool | Version |
|---|---|---|
| Place, edit, align and batch-process MathType equations in InDesign; exchange LaTeX/MathML and convert suitable simple equations to text. | [MT-Script](https://github.com/mt-script/MT-Script) | **1.0.0.4** |
| Convert native Word OMML equations into editable MathType objects in a separate DOCX copy. | [DocxMathType](https://github.com/mt-script/DocxMathType) | **1.0.0.7** |
| Move a LaTeX manuscript into InDesign through IDML, or export an IDML publication as a LaTeX project. | [IDMLBridge](https://github.com/mt-script/IDMLBridge) | **0.2.21.0** |
| Configure MathType FontInfo and Byte encodings; prepare compatible font copies using the source glyph outlines. | [MathTypeFontManager](https://github.com/mt-script/MathTypeFontManager) | **1.0.0.34** |
| Recover editable MathType objects when equations in DOCX have become pictures but usable equation data remain. | [MTDocxRecovery](https://github.com/mt-script/MTDocxRecovery) | **1.0.0.11** |

## Documentation and downloads

| Product | Illustrated guides | Official download page |
|---|---|---|
| MT-Script | [English](https://github.com/mt-script/MT-Script/blob/main/docs/guide.en.md) · [Русский](https://github.com/mt-script/MT-Script/blob/main/docs/guide.ru.md) | [Complete Windows package](https://mtscript.ru/mtscript/download/en) |
| DocxMathType | [English](https://github.com/mt-script/DocxMathType/blob/main/docs/guide.en.md) · [Русский](https://github.com/mt-script/DocxMathType/blob/main/docs/guide.ru.md) | [Download](https://mtscript.ru/documents/item/en/docxmathtype#docxmathtype-download) |
| IDMLBridge | [English](https://github.com/mt-script/IDMLBridge/blob/main/docs/guide.en.md) · [Русский](https://github.com/mt-script/IDMLBridge/blob/main/docs/guide.ru.md) | [Download](https://mtscript.ru/documents/item/en/idmlbridge#idmlbridge-download) |
| MathTypeFontManager | [English](https://github.com/mt-script/MathTypeFontManager/blob/main/docs/guide.en.md) · [Русский](https://github.com/mt-script/MathTypeFontManager/blob/main/docs/guide.ru.md) | [Download](https://mtscript.ru/documents/item/en/mathtypefontmanager#mathtypefontmanager-download) |
| MTDocxRecovery | [English](https://github.com/mt-script/MTDocxRecovery/blob/main/docs/guide.en.md) · [Русский](https://github.com/mt-script/MTDocxRecovery/blob/main/docs/guide.ru.md) | [Download](https://mtscript.ru/documents/item/en/mtdocxrecovery#mtdocxrecovery-download) |

The repositories contain **documentation and screenshots**. The MT-Script repository also contains the published ExtendScript scripts. Application executables and the source code of the closed applications are not stored here. **GitHub's “Code → Download ZIP” downloads repository materials; get the complete working programs from the website.**

## A few common workflows

- **Word equations → InDesign:** convert OMML with DocxMathType, check the result in Word, then use MT-Script for the InDesign equation workflow.
- **Equations have become pictures:** try MTDocxRecovery when MTEF, MathML or LaTeX data survive. It does not recognize formulas from pixels or perform OCR.
- **LaTeX ↔ InDesign:** use IDMLBridge with the relevant project assets and an IDML template for the LaTeX-to-IDML direction. Review the converted layout and equations.
- **Incorrect Cyrillic or other national characters in MathType:** inspect the font and its mapping with MathTypeFontManager. Creating a compatible font requires the necessary glyphs in the source font; Byte mode is documented, and Word encoding support is still in development.

## Availability and licensing

**DocxMathType, IDMLBridge and MTDocxRecovery are free to download and use.** MT-Script requires its own license. MathTypeFontManager provides inspection and manual configuration operations without an MT-Script license; generating a new OTF + ENC family requires a valid MT-Script license. See the individual guides and [current MT-Script terms](https://mtscript.ru/mtscript/buy/en).

Software requirements depend on the operation. The tools do not include licenses for MathType, Microsoft Word, Adobe InDesign or source fonts. No open-source license is assigned to the repositories; see each repository's `NOTICE.md`.

## Support and demonstrations

Visit [mtscript.ru](https://mtscript.ru), watch the [MT-Script channel](https://www.youtube.com/@mt-script), or write to [mvlad48@gmail.com](mailto:mvlad48@gmail.com). For a problem report, include the tool version, your relevant application versions, the exact message and a small reproducible example. Send license and activation questions directly to the developer.

These are independent products that complement MathType and Adobe InDesign. They are not affiliated with, sponsored by or endorsed by Adobe or Maths for More S.L. (WIRIS). MathType is a registered trademark of Maths for More S.L.; Adobe and InDesign are trademarks or registered trademarks of Adobe. Other names and trademarks belong to their respective owners.
