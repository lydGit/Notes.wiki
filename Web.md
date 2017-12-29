# Web界面显示转PDF文件
## 功能要求：把H5的网页报表转成PDF文件 参考：[Android Webview生成和导出PDF解决方案探索](https://www.jianshu.com/p/d82bd61b11a4) 
## 1:PdfDocument,PrintedPdfDocument
  实现的功能差不多，都是把View中显示的内容转成PDF的格式，主要不同的是PrintedPdfDocument可以设置打印参数，如纸张大小，像素等！但是WebView中他只会转换界面显示的内容，不显示的部分做转换！([PdfDocument](http://android.xsoftlab.net/reference/android/graphics/pdf/PdfDocument.html)|[PrintedPdfDocument](http://android.xsoftlab.net/reference/android/print/pdf/PrintedPdfDocument.html))
## 2:PrintManager
  调用系统打印方法，弹出一个系统窗口对打印参数进行设置或打印效果进行预览。
>>> PrintManager printManager = (PrintManager) getSystemService(Context.PRINT_SERVICE);

    // Get a print adapter instance
    // MyCreatePrintDocumentAdapter为继承PrintDocumentAdapter抽象类的子类
    PrintDocumentAdapter printAdapter = new MyCreatePrintDocumentAdapter();

    // Create a print job with name and adapter instance
    String jobName = context.getString(com.sumxiang.noteapp.R.string.app_name) + " Document";

    PrintAttributes attributes = new PrintAttributes.Builder()
            .setMediaSize(PrintAttributes.MediaSize.ISO_A4)
            .setResolution(new PrintAttributes.Resolution("id", Context.PRINT_SERVICE, 300, 300))
            .setColorMode(PrintAttributes.COLOR_MODE_COLOR)
            .setMinMargins(PrintAttributes.Margins.NO_MARGINS)
            .build();

    // 这里第三个参数可以传自定义attributes，也可以直接传null，此时将使用默认配置。
    printManager.print(jobName, printAdapter, attributes);

作者：RunningBun
链接：https://www.jianshu.com/p/d82bd61b11a4
來源：简书
著作权归作者所有。商业转载请联系作者获得授权，非商业转载请注明出处。