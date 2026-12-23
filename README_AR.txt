نظام إدارة مكتبة صغيرة - SmallLibraryApp

المتطلبات:
- Windows
- .NET 10 SDK (أو إصدار مستقر متوافق مع المشروع)
- XAMPP / MariaDB شغال
- قاعدة بيانات smalllibrarydb والجداول books وborrowers وborrowings
- اتصال MySQL الافتراضي: root بدون كلمة مرور، على المنفذ 3306

التشغيل:
1. فك ضغط الملف.
2. افتح مجلد SmallLibraryApp في VS Code.
3. افتح Terminal داخل المجلد الذي يحتوي على SmallLibraryApp.csproj.
4. نفذ:
   dotnet restore
   dotnet run

إذا كان اتصال قاعدة البيانات عندك مختلفًا:
افتح Database.cs وعدل ConnectionString.

الجداول المطلوبة:
books:
BookID, Title, Author, Category, Status

borrowers:
BorrowerID, FullName, Phone

borrowings:
BorrowingID, BookID, BorrowerID, BorrowDate, DueDate, ReturnDate

ملاحظات:
- يجب أن تكون BookID وBorrowerID وBorrowingID مفاتيح أساسية.
- يجب أن يكون BookID في borrowings مفتاحًا أجنبيًا إلى books.BookID.
- يجب أن يكون BorrowerID في borrowings مفتاحًا أجنبيًا إلى borrowers.BorrowerID.
- قيم حالة الكتاب المستخدمة في التطبيق: Available وBorrowed.
- الإرجاع يسجل ReturnDate ولا يحذف سجل الاستعارة.
