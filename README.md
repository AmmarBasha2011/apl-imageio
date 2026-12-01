# مكتبة imageio للغة APL

قراءة وكتابة الصور. كلمات عربية للغة APL تلف حزمة Python الحقيقية `imageio`.

## التثبيت

```
عمار مكتبة تحميل imageio
```

أو من داخل مشروعك:

```apl
استورد imageio
```

## الاستخدام

المكتبة بتلف حزمة Python اسمها `imageio`، فلازم تكون متسطبة:

```
pip install imageio
```

## الكلمات اللي بتضيفها

**245 عنصراً عربياً** (الدوال: 211، الثوابت: 34).

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `ايميج_ايو_إعداد_بلوجينس_بلوجين_إعداد` | `imageio.config.plugins.PluginConfig` | دالة |
| `ايميج_ايو_إعداد_يكستينسيونس_ملف_يكستينسيون` | `imageio.config.extensions.FileExtension` | دالة |
| `ايميج_ايو_إعداد_يكستينسيونس_ملف_يكستينسيون_ريسيت` | `imageio.config.extensions.FileExtension.reset` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_بسدف_فورمات` | `imageio.plugins.bsdf.BsdfFormat` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_جلب_بسدف_سيرياليزير` | `imageio.plugins.bsdf.get_bsdf_serializer` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_يماج` | `imageio.plugins.bsdf.Image` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_يماج_2_D` | `imageio.plugins.bsdf.Image2D` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_يماج_3_D` | `imageio.plugins.bsdf.Image3D` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_يماج_جلب_اري` | `imageio.plugins.bsdf.Image.get_array` | دالة |
| `ايميج_ايو_بلوجينس_بسدف_يماج_جلب_ميتا` | `imageio.plugins.bsdf.Image.get_meta` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين` | `imageio.plugins.pillow.PillowPlugin` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_أغلق` | `imageio.plugins.pillow.PillowPlugin.close` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_اقرأ` | `imageio.plugins.pillow.PillowPlugin.read` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_اكتب` | `imageio.plugins.pillow.PillowPlugin.write` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_بروبيرتيس` | `imageio.plugins.pillow.PillowPlugin.properties` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_تكرار` | `imageio.plugins.pillow.PillowPlugin.iter` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_جلب_ميتا` | `imageio.plugins.pillow.PillowPlugin.get_meta` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_بلوجين_ميتاداتا` | `imageio.plugins.pillow.PillowPlugin.metadata` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_بيلو_فيرسيون` | `imageio.plugins.pillow.pillow_version` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_JPEG_2000_فورمات` | `imageio.plugins.pillow_legacy.JPEG2000Format` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_JPEG_فورمات` | `imageio.plugins.pillow_legacy.JPEGFormat` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_PNG_فورمات` | `imageio.plugins.pillow_legacy.PNGFormat` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_بيل_تري_اقرأ` | `imageio.plugins.pillow_legacy.pil_try_read` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_بيل_جلب_فرام` | `imageio.plugins.pillow_legacy.pil_get_frame` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_بيلو_فورمات` | `imageio.plugins.pillow_legacy.PillowFormat` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_ساف_بيلو_أغلق` | `imageio.plugins.pillow_legacy.save_pillow_close` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_نداري_إلى_بيل` | `imageio.plugins.pillow_legacy.ndarray_to_pil` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_معلومات_جينيرات_معلومات` | `imageio.plugins.pillow_info.generate_info` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_GIF_فورمات` | `imageio.plugins.pillowmulti.GIFFormat` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_TIFF_فورمات` | `imageio.plugins.pillowmulti.TIFFFormat` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير` | `imageio.plugins.pillowmulti.GifWriter` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_أضف_يماج` | `imageio.plugins.pillowmulti.GifWriter.add_image` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_أغلق` | `imageio.plugins.pillowmulti.GifWriter.close` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_اكتب_هيدير` | `imageio.plugins.pillowmulti.GifWriter.write_header` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_اكتب_يماج` | `imageio.plugins.pillowmulti.GifWriter.write_image` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_جلب_اب_يكست` | `imageio.plugins.pillowmulti.GifWriter.getAppExt` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_جلب_جرافيكس_كونترول_يكست` | `imageio.plugins.pillowmulti.GifWriter.getGraphicsControlExt` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_جلب_سوب_ريكتانجل` | `imageio.plugins.pillowmulti.GifWriter.getSubRectangle` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_جلب_يماج_ديسكريبتور` | `imageio.plugins.pillowmulti.GifWriter.getImageDescriptor` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_جيثيدير_انيم` | `imageio.plugins.pillowmulti.GifWriter.getheaderAnim` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_جيف_وريتير_كونفير_إلى_PIL` | `imageio.plugins.pillowmulti.GifWriter.converToPIL` | دالة |
| `ايميج_ايو_بلوجينس_بيلومولتي_صحيح_إلى_بين` | `imageio.plugins.pillowmulti.intToBin` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_تيف_فورمات` | `imageio.plugins.tifffile.TiffFormat` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين` | `imageio.plugins.tifffile_v3.TifffilePlugin` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_أغلق` | `imageio.plugins.tifffile_v3.TifffilePlugin.close` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_اقرأ` | `imageio.plugins.tifffile_v3.TifffilePlugin.read` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_اكتب` | `imageio.plugins.tifffile_v3.TifffilePlugin.write` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_بروبيرتيس` | `imageio.plugins.tifffile_v3.TifffilePlugin.properties` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_تكرار` | `imageio.plugins.tifffile_v3.TifffilePlugin.iter` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_تكرار_باجيس` | `imageio.plugins.tifffile_v3.TifffilePlugin.iter_pages` | دالة |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_تيفيل_بلوجين_ميتاداتا` | `imageio.plugins.tifffile_v3.TifffilePlugin.metadata` | دالة |
| `ايميج_ايو_بلوجينس_جدال_جدال_فورمات` | `imageio.plugins.gdal.GdalFormat` | دالة |
| `ايميج_ايو_بلوجينس_جدال_حمّل_ليب` | `imageio.plugins.gdal.load_lib` | دالة |
| `ايميج_ايو_بلوجينس_جراب_أساس_جراب_فورمات` | `imageio.plugins.grab.BaseGrabFormat` | دالة |
| `ايميج_ايو_بلوجينس_جراب_سكرين_جراب_فورمات` | `imageio.plugins.grab.ScreenGrabFormat` | دالة |
| `ايميج_ايو_بلوجينس_جراب_كليبورد_جراب_فورمات` | `imageio.plugins.grab.ClipboardGrabFormat` | دالة |
| `ايميج_ايو_بلوجينس_ديكوم_جلب_جدكمكونف_يكس` | `imageio.plugins.dicom.get_gdcmconv_exe` | دالة |
| `ايميج_ايو_بلوجينس_ديكوم_جلب_دكمدجبيج_يكس` | `imageio.plugins.dicom.get_dcmdjpeg_exe` | دالة |
| `ايميج_ايو_بلوجينس_ديكوم_حمّل_ليب` | `imageio.plugins.dicom.load_lib` | دالة |
| `ايميج_ايو_بلوجينس_ديكوم_ديكوم_فورمات` | `imageio.plugins.dicom.DicomFormat` | دالة |
| `ايميج_ايو_بلوجينس_سب_SDT_كونترول_سبيك` | `imageio.plugins.spe.SDTControlSpec` | دالة |
| `ايميج_ايو_بلوجينس_سب_SDT_كونترول_سبيك_بارس_كومينتس` | `imageio.plugins.spe.SDTControlSpec.parse_comments` | دالة |
| `ايميج_ايو_بلوجينس_سب_SDT_كونترول_سبيك_جلب_تاريخ_ووقت` | `imageio.plugins.spe.SDTControlSpec.get_datetime` | دالة |
| `ايميج_ايو_بلوجينس_سب_SDT_كونترول_سبيك_جلب_كومينت_فيرسيون` | `imageio.plugins.spe.SDTControlSpec.get_comment_version` | دالة |
| `ايميج_ايو_بلوجينس_سب_SDT_كونترول_سبيك_يكستراكت_ميتاداتا` | `imageio.plugins.spe.SDTControlSpec.extract_metadata` | دالة |
| `ايميج_ايو_بلوجينس_سب_روي_اري_إلى_قاموس` | `imageio.plugins.spe.roi_array_to_dict` | دالة |
| `ايميج_ايو_بلوجينس_سب_سب_بلوجين` | `imageio.plugins.spe.SpePlugin` | دالة |
| `ايميج_ايو_بلوجينس_سب_سب_بلوجين_اقرأ` | `imageio.plugins.spe.SpePlugin.read` | دالة |
| `ايميج_ايو_بلوجينس_سب_سب_بلوجين_بروبيرتيس` | `imageio.plugins.spe.SpePlugin.properties` | دالة |
| `ايميج_ايو_بلوجينس_سب_سب_بلوجين_تكرار` | `imageio.plugins.spe.SpePlugin.iter` | دالة |
| `ايميج_ايو_بلوجينس_سب_سب_بلوجين_ميتاداتا` | `imageio.plugins.spe.SpePlugin.metadata` | دالة |
| `ايميج_ايو_بلوجينس_سب_سبيك` | `imageio.plugins.spe.Spec` | دالة |
| `ايميج_ايو_بلوجينس_سوف_SWF_فورمات` | `imageio.plugins.swf.SWFFormat` | دالة |
| `ايميج_ايو_بلوجينس_سوف_حمّل_ليب` | `imageio.plugins.swf.load_lib` | دالة |
| `ايميج_ايو_بلوجينس_سيمبليتك_حمّل_ليب` | `imageio.plugins.simpleitk.load_lib` | دالة |
| `ايميج_ايو_بلوجينس_سيمبليتك_يتك_فورمات` | `imageio.plugins.simpleitk.ItkFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماج_فريماج_بمب_فورمات` | `imageio.plugins.freeimage.FreeimageBmpFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماج_فريماج_بنج_فورمات` | `imageio.plugins.freeimage.FreeimagePngFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماج_فريماج_بنم_فورمات` | `imageio.plugins.freeimage.FreeimagePnmFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماج_فريماج_جبيج_فورمات` | `imageio.plugins.freeimage.FreeimageJpegFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماج_فريماج_فورمات` | `imageio.plugins.freeimage.FreeimageFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماجيمولتي_جيف_فورمات` | `imageio.plugins.freeimagemulti.GifFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماجيمولتي_فريماج_مولتي` | `imageio.plugins.freeimagemulti.FreeimageMulti` | دالة |
| `ايميج_ايو_بلوجينس_فريماجيمولتي_منج_فورمات` | `imageio.plugins.freeimagemulti.MngFormat` | دالة |
| `ايميج_ايو_بلوجينس_فريماجيمولتي_يكو_فورمات` | `imageio.plugins.freeimagemulti.IcoFormat` | دالة |
| `ايميج_ايو_بلوجينس_فيتس_حمّل_ليب` | `imageio.plugins.fits.load_lib` | دالة |
| `ايميج_ايو_بلوجينس_فيتس_فيتس_فورمات` | `imageio.plugins.fits.FitsFormat` | دالة |
| `ايميج_ايو_بلوجينس_فيسيم_فيسيم_فورمات` | `imageio.plugins.feisem.FEISEMFormat` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_F_01_راو_فورمات` | `imageio.plugins.lytro.LytroF01RawFormat` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_F_01_راو_فورمات_ريرانج_بيتس` | `imageio.plugins.lytro.LytroF01RawFormat.rearrange_bits` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_فورمات` | `imageio.plugins.lytro.LytroFormat` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_لفب_فورمات` | `imageio.plugins.lytro.LytroLfpFormat` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_لفر_فورمات` | `imageio.plugins.lytro.LytroLfrFormat` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_يلوم_راو_فورمات` | `imageio.plugins.lytro.LytroIllumRawFormat` | دالة |
| `ايميج_ايو_بلوجينس_ليترو_ليترو_يلوم_راو_فورمات_ريرانج_بيتس` | `imageio.plugins.lytro.LytroIllumRawFormat.rearrange_bits` | دالة |
| `ايميج_ايو_بلوجينس_نبز_نبز_فورمات` | `imageio.plugins.npz.NpzFormat` | دالة |
| `ايميج_ايو_بلوجينس_وبينكف_افتح_CV_بلوجين` | `imageio.plugins.opencv.OpenCVPlugin` | دالة |
| `ايميج_ايو_بلوجينس_وبينكف_افتح_CV_بلوجين_اقرأ` | `imageio.plugins.opencv.OpenCVPlugin.read` | دالة |
| `ايميج_ايو_بلوجينس_وبينكف_افتح_CV_بلوجين_اكتب` | `imageio.plugins.opencv.OpenCVPlugin.write` | دالة |
| `ايميج_ايو_بلوجينس_وبينكف_افتح_CV_بلوجين_بروبيرتيس` | `imageio.plugins.opencv.OpenCVPlugin.properties` | دالة |
| `ايميج_ايو_بلوجينس_وبينكف_افتح_CV_بلوجين_تكرار` | `imageio.plugins.opencv.OpenCVPlugin.iter` | دالة |
| `ايميج_ايو_بلوجينس_وبينكف_افتح_CV_بلوجين_ميتاداتا` | `imageio.plugins.opencv.OpenCVPlugin.metadata` | دالة |
| `ايميج_ايو_بلوجينس_يكسامبل_دومي_فورمات` | `imageio.plugins.example.DummyFormat` | دالة |
| `ايميج_ايو_ف_2_إلى_نبيتيس` | `imageio.v2.to_nbytes` | دالة |
| `ايميج_ايو_ف_2_جلب_ريدير` | `imageio.v2.get_reader` | دالة |
| `ايميج_ايو_ف_2_جلب_وريتير` | `imageio.v2.get_writer` | دالة |
| `ايميج_ايو_ف_2_ديسيفير_فورمات_ارج` | `imageio.v2.decypher_format_arg` | دالة |
| `ايميج_ايو_ف_2_فولريد` | `imageio.v2.volread` | دالة |
| `ايميج_ايو_ف_2_فولوريت` | `imageio.v2.volwrite` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير` | `imageio.v2.LegacyReader` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_أغلق` | `imageio.v2.LegacyReader.close` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_تكرار_بيانات` | `imageio.v2.LegacyReader.iter_data` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_جلب_التالي_بيانات` | `imageio.v2.LegacyReader.get_next_data` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_جلب_بيانات` | `imageio.v2.LegacyReader.get_data` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_جلب_طول` | `imageio.v2.LegacyReader.get_length` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_جلب_ميتا_بيانات` | `imageio.v2.LegacyReader.get_meta_data` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_ريدير_ضبط_يماج_فهرس` | `imageio.v2.LegacyReader.set_image_index` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_وريتير` | `imageio.v2.LegacyWriter` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_وريتير_أغلق` | `imageio.v2.LegacyWriter.close` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_وريتير_ألحق_بيانات` | `imageio.v2.LegacyWriter.append_data` | دالة |
| `ايميج_ايو_ف_2_ليجاسي_وريتير_ضبط_ميتا_بيانات` | `imageio.v2.LegacyWriter.set_meta_data` | دالة |
| `ايميج_ايو_ف_2_مفولريد` | `imageio.v2.mvolread` | دالة |
| `ايميج_ايو_ف_2_مفولوريت` | `imageio.v2.mvolwrite` | دالة |
| `ايميج_ايو_ف_2_ميمريد` | `imageio.v2.mimread` | دالة |
| `ايميج_ايو_ف_2_ميموريت` | `imageio.v2.mimwrite` | دالة |
| `ايميج_ايو_ف_2_هل_باتش` | `imageio.v2.is_batch` | دالة |
| `ايميج_ايو_ف_2_هل_فولوم` | `imageio.v2.is_volume` | دالة |
| `ايميج_ايو_ف_2_هيلب` | `imageio.v2.help` | دالة |
| `ايميج_ايو_ف_2_يمريد` | `imageio.v2.imread` | دالة |
| `ايميج_ايو_ف_2_يموريت` | `imageio.v2.imwrite` | دالة |
| `ايميج_ايو_ف_3_يمبروبس` | `imageio.v3.improps` | دالة |
| `ايميج_ايو_ف_3_يمريد` | `imageio.v3.imread` | دالة |
| `ايميج_ايو_ف_3_يموريت` | `imageio.v3.imwrite` | دالة |
| `ايميج_ايو_ف_3_يميتا` | `imageio.v3.immeta` | دالة |
| `ايميج_ايو_ف_3_يميتير` | `imageio.v3.imiter` | دالة |
| `ايميج_ايو_فريز_جلب_يكسكلوديس` | `imageio.freeze.get_excludes` | دالة |
| `ايميج_ايو_فريز_جلب_ينكلوديس` | `imageio.freeze.get_includes` | دالة |
| `ايميج_ايو_كور_ريكويست_IO_نمط` | `imageio.core.request.IOMode` | دالة |
| `ايميج_ايو_كور_ريكويست_اقرأ_ن_بايتات` | `imageio.core.request.read_n_bytes` | دالة |
| `ايميج_ايو_كور_ريكويست_ريكويست` | `imageio.core.request.Request` | دالة |
| `ايميج_ايو_كور_ريكويست_ريكويست_جلب_لوكال_فيلينام` | `imageio.core.request.Request.get_local_filename` | دالة |
| `ايميج_ايو_كور_ريكويست_ريكويست_جلب_ملف` | `imageio.core.request.Request.get_file` | دالة |
| `ايميج_ايو_كور_ريكويست_ريكويست_جلب_نتيجة` | `imageio.core.request.Request.get_result` | دالة |
| `ايميج_ايو_كور_ريكويست_ريكويست_فينيش` | `imageio.core.request.Request.finish` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت` | `imageio.core.request.SeekableFileObject` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_أغلق` | `imageio.core.request.SeekableFileObject.close` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_ابحث` | `imageio.core.request.SeekableFileObject.seek` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_اقرأ` | `imageio.core.request.SeekableFileObject.read` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_تيل` | `imageio.core.request.SeekableFileObject.tell` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_ريدلين` | `imageio.core.request.SeekableFileObject.readline` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_سيكابل` | `imageio.core.request.SeekableFileObject.seekable` | دالة |
| `ايميج_ايو_كور_ريكويست_سيكابل_ملف_وبجيكت_يساتي` | `imageio.core.request.SeekableFileObject.isatty` | دالة |
| `ايميج_ايو_كور_ريكويست_نمط` | `imageio.core.request.Mode` | دالة |
| `ايميج_ايو_كور_ريكويست_يماج_نمط` | `imageio.core.request.ImageMode` | دالة |
| `ايميج_ايو_كور_ريكويست_ينيتياليزاتيون_خطأ` | `imageio.core.request.InitializationError` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3` | `imageio.core.v3_plugin_api.PluginV3` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3_أغلق` | `imageio.core.v3_plugin_api.PluginV3.close` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3_اقرأ` | `imageio.core.v3_plugin_api.PluginV3.read` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3_اكتب` | `imageio.core.v3_plugin_api.PluginV3.write` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3_بروبيرتيس` | `imageio.core.v3_plugin_api.PluginV3.properties` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3_تكرار` | `imageio.core.v3_plugin_api.PluginV3.iter` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_بلوجين_V_3_ميتاداتا` | `imageio.core.v3_plugin_api.PluginV3.metadata` | دالة |
| `ايميج_ايو_كور_ف_3_بلوجين_ابي_يماج_بروبيرتيس` | `imageio.core.v3_plugin_api.ImageProperties` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات` | `imageio.core.format.Format` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_جلب_ريدير` | `imageio.core.format.Format.get_reader` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_جلب_وريتير` | `imageio.core.format.Format.get_writer` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_كان_اقرأ` | `imageio.core.format.Format.can_read` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_كان_اكتب` | `imageio.core.format.Format.can_write` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير` | `imageio.core.format.FormatManager` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير_أضف_فورمات` | `imageio.core.format.FormatManager.add_format` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير_جلب_فورمات_ناميس` | `imageio.core.format.FormatManager.get_format_names` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير_رتّب` | `imageio.core.format.FormatManager.sort` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير_سيرتش_اقرأ_فورمات` | `imageio.core.format.FormatManager.search_read_format` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير_سيرتش_اكتب_فورمات` | `imageio.core.format.FormatManager.search_write_format` | دالة |
| `ايميج_ايو_كور_فورمات_فورمات_ماناجير_شو` | `imageio.core.format.FormatManager.show` | دالة |
| `ايميج_ايو_كور_فيتشينج_جلب_ريموت_ملف` | `imageio.core.fetching.get_remote_file` | دالة |
| `ايميج_ايو_كور_فيتشينج_نيد_دونلود_خطأ` | `imageio.core.fetching.NeedDownloadError` | دالة |
| `ايميج_ايو_كور_فيتشينج_ينتيرنيت_نوت_الويد_خطأ` | `imageio.core.fetching.InternetNotAllowedError` | دالة |
| `ايميج_ايو_كور_فيندليب_جينيرات_كانديدات_ليبس` | `imageio.core.findlib.generate_candidate_libs` | دالة |
| `ايميج_ايو_كور_فيندليب_حمّل_ليب` | `imageio.core.findlib.load_lib` | دالة |
| `ايميج_ايو_كور_فيندليب_لوكس_ليب` | `imageio.core.findlib.looks_lib` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_اقرأ` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.read` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_اكتب` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.write` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_بروبيرتيس` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.properties` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_تكرار` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.iter` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_جلب_ميتا` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.get_meta` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_ليجاسي_جلب_ريدير` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.legacy_get_reader` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_ليجاسي_جلب_وريتير` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.legacy_get_writer` | دالة |
| `ايميج_ايو_كور_ليجاسي_بلوجين_غلاف_ليجاسي_بلوجين_ميتاداتا` | `imageio.core.legacy_plugin_wrapper.LegacyPlugin.metadata` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور` | `imageio.core.util.BaseProgressIndicator` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_اكتب` | `imageio.core.util.BaseProgressIndicator.write` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_بدء` | `imageio.core.util.BaseProgressIndicator.start` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_ستاتوس` | `imageio.core.util.BaseProgressIndicator.status` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_ضبط_بروجريس` | `imageio.core.util.BaseProgressIndicator.set_progress` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_فيل` | `imageio.core.util.BaseProgressIndicator.fail` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_فينيش` | `imageio.core.util.BaseProgressIndicator.finish` | دالة |
| `ايميج_ايو_كور_وتيل_أساس_بروجريس_ينديكاتور_ينكريس_بروجريس` | `imageio.core.util.BaseProgressIndicator.increase_progress` | دالة |
| `ايميج_ايو_كور_وتيل_ابداتا_دير` | `imageio.core.util.appdata_dir` | دالة |
| `ايميج_ايو_كور_وتيل_اري` | `imageio.core.util.Array` | دالة |
| `ايميج_ايو_كور_وتيل_اساري` | `imageio.core.util.asarray` | دالة |
| `ايميج_ايو_كور_وتيل_جلب_بلاتفورم` | `imageio.core.util.get_platform` | دالة |
| `ايميج_ايو_كور_وتيل_ريساورك_باكاج_دير` | `imageio.core.util.resource_package_dir` | دالة |
| `ايميج_ايو_كور_وتيل_ريساورك_ديرس` | `imageio.core.util.resource_dirs` | دالة |
| `ايميج_ايو_كور_وتيل_ستداوت_بروجريس_ينديكاتور` | `imageio.core.util.StdoutProgressIndicator` | دالة |
| `ايميج_ايو_كور_وتيل_قاموس` | `imageio.core.util.Dict` | دالة |
| `ايميج_ايو_كور_وتيل_ورلوبين` | `imageio.core.util.urlopen` | دالة |
| `ايميج_ايو_كور_وتيل_يماج_اس_وينت` | `imageio.core.util.image_as_uint` | دالة |
| `ايميج_ايو_كور_وتيل_يملك_مودول` | `imageio.core.util.has_module` | دالة |
| `ايميج_ايو_كور_يموبين_يموبين` | `imageio.core.imopen.imopen` | دالة |
| `ايميج_ايو_يمريد` | `imageio.imread` | دالة |
| `ايميج_ايو_بلوجينس_بيلو_URI_BYTES` | `imageio.plugins.pillow.URI_BYTES` | ثابت |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_URI_BYTES` | `imageio.plugins.pillow_legacy.URI_BYTES` | ثابت |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_URI_FILE` | `imageio.plugins.pillow_legacy.URI_FILE` | ثابت |
| `ايميج_ايو_بلوجينس_بيلو_ليجاسي_جينيريك_DOCS` | `imageio.plugins.pillow_legacy.GENERIC_DOCS` | ثابت |
| `ايميج_ايو_بلوجينس_تيفيل_URI_BYTES` | `imageio.plugins.tifffile.URI_BYTES` | ثابت |
| `ايميج_ايو_بلوجينس_تيفيل_URI_FILE` | `imageio.plugins.tifffile.URI_FILE` | ثابت |
| `ايميج_ايو_بلوجينس_تيفيل_ف_3_URI_BYTES` | `imageio.plugins.tifffile_v3.URI_BYTES` | ثابت |
| `ايميج_ايو_بلوجينس_سوف_HTML` | `imageio.plugins.swf.HTML` | ثابت |
| `ايميج_ايو_بلوجينس_فريماج_ريتورن_BYTES` | `imageio.plugins.freeimage.RETURN_BYTES` | ثابت |
| `ايميج_ايو_بلوجينس_ليترو_DATA_تشونكس_F01` | `imageio.plugins.lytro.DATA_CHUNKS_F01` | ثابت |
| `ايميج_ايو_بلوجينس_ليترو_DATA_تشونكس_ILLUM` | `imageio.plugins.lytro.DATA_CHUNKS_ILLUM` | ثابت |
| `ايميج_ايو_بلوجينس_ليترو_SHA1_طول` | `imageio.plugins.lytro.SHA1_LENGTH` | ثابت |
| `ايميج_ايو_بلوجينس_ليترو_SIZE_طول` | `imageio.plugins.lytro.SIZE_LENGTH` | ثابت |
| `ايميج_ايو_بلوجينس_ليترو_بادينج_طول` | `imageio.plugins.lytro.PADDING_LENGTH` | ثابت |
| `ايميج_ايو_بلوجينس_ليترو_هيدير_طول` | `imageio.plugins.lytro.HEADER_LENGTH` | ثابت |
| `ايميج_ايو_بلوجينس_وبينكف_URI_BYTES` | `imageio.plugins.opencv.URI_BYTES` | ثابت |
| `ايميج_ايو_ريتورن_BYTES` | `imageio.RETURN_BYTES` | ثابت |
| `ايميج_ايو_ف_2_ريتورن_BYTES` | `imageio.v2.RETURN_BYTES` | ثابت |
| `ايميج_ايو_ف_2_ميمتيست_افتراضي_MIM` | `imageio.v2.MEMTEST_DEFAULT_MIM` | ثابت |
| `ايميج_ايو_ف_2_ميمتيست_افتراضي_MVOL` | `imageio.v2.MEMTEST_DEFAULT_MVOL` | ثابت |
| `ايميج_ايو_كور_IS_PYPY` | `imageio.core.IS_PYPY` | ثابت |
| `ايميج_ايو_كور_ريتورن_BYTES` | `imageio.core.RETURN_BYTES` | ثابت |
| `ايميج_ايو_كور_ريكويست_URI_BYTES` | `imageio.core.request.URI_BYTES` | ثابت |
| `ايميج_ايو_كور_ريكويست_URI_FILE` | `imageio.core.request.URI_FILE` | ثابت |
| `ايميج_ايو_كور_ريكويست_URI_FTP` | `imageio.core.request.URI_FTP` | ثابت |
| `ايميج_ايو_كور_ريكويست_URI_HTTP` | `imageio.core.request.URI_HTTP` | ثابت |
| `ايميج_ايو_كور_ريكويست_URI_زيبيد` | `imageio.core.request.URI_ZIPPED` | ثابت |
| `ايميج_ايو_كور_ريكويست_URI_فيلينام` | `imageio.core.request.URI_FILENAME` | ثابت |
| `ايميج_ايو_كور_ريكويست_ريتورن_BYTES` | `imageio.core.request.RETURN_BYTES` | ثابت |
| `ايميج_ايو_كور_فيندليب_سيستيم_LIBS_ONLY` | `imageio.core.findlib.SYSTEM_LIBS_ONLY` | ثابت |
| `ايميج_ايو_كور_فيندليب_لوكالدير` | `imageio.core.findlib.LOCALDIR` | ثابت |
| `ايميج_ايو_كور_وتيل_IS_PYPY` | `imageio.core.util.IS_PYPY` | ثابت |
| `ايميج_ايو_كور_وتيل_THIS_DIR` | `imageio.core.util.THIS_DIR` | ثابت |
| `ايميج_ايو_كور_يموبين_URI_فيلينام` | `imageio.core.imopen.URI_FILENAME` | ثابت |
