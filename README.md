# [StockSage Research · Public edition](https://github.com/swonyu/stocksage-research)

This read-only page links to the Mac app for market research and paper trading. In the [second test](https://github.com/swonyu/stocksage-research/blob/main/tools/CheckDrawdown.swift#L7), four values fall below the peak of 100. Why does the longest drawdown last only three observations?

The [Swift calculation](https://github.com/swonyu/stocksage-research/blob/main/StockSage/Sources/StockSage/StockSageDrawdown.swift#L32-L54) resets the count when the value returns to 100. [Run the example offline](https://github.com/swonyu/stocksage-research/blob/main/docs/DRAWDOWN.md) with synthetic data and look for `longest run 3` on the second line.

<details dir="rtl" lang="ar">
<summary>بالعربية</summary>

<p dir="rtl">
هذه الصفحة للقراءة فقط. تتيح لك <a href="https://github.com/swonyu/stocksage-research">النسخة البحثية للماك</a> دراسة السوق وتسجيل صفقات افتراضية. في <a href="https://github.com/swonyu/stocksage-research/blob/main/tools/CheckDrawdown.swift#L7">الاختبار الثاني</a> أربع قراءات أقل من القمة البالغة 100. لماذا اقتصرت أطول فترة تراجع على ثلاث قراءات؟
</p>
<p dir="rtl">
يعود العدّاد إلى الصفر في <a href="https://github.com/swonyu/stocksage-research/blob/main/StockSage/Sources/StockSage/StockSageDrawdown.swift#L32-L54">دالة حساب التراجع</a> بمجرد عودة القيمة إلى 100. <a href="https://github.com/swonyu/stocksage-research/blob/main/docs/DRAWDOWN.md">شغّل المثال محليًا</a> ببيانات افتراضية وراجع السطر الثاني من النتائج.
</p>
</details>
