# موقع Ahmed Awad

## رفع الموقع على GitHub (مرة واحدة)
1. اعمل حساب على github.com.
2. اضغط New repository، سميه `ahmedawad`، واختاره **Public**، واضغط Create.
3. اضغط "uploading an existing file"، ارفع `index.html` و `admin.html` و `products.json` و `README.md`، واضغط Commit changes.
4. ادخل Settings ثم Pages. في Source اختار "Deploy from a branch"، والفرع `main`، والفولدر `/ (root)`، واضغط Save.
5. بعد دقيقة أو اتنين:
   - الموقع: `https://abc609107-cloud.github.io/ahmedawad/`
   - لوحة التحكم: `https://abc609107-cloud.github.io/ahmedawad/admin.html`

## مفتاح دخول لوحة التحكم
1. من صورة حسابك: Settings ثم Developer settings ثم Personal access tokens ثم Fine-grained tokens.
2. اضغط Generate new token وحدد مدة صلاحية.
3. في Repository access اختار **Only select repositories** وحدد `ahmedawad` بس.
4. في Permissions ضيف **Contents** وخليها **Read and write**.
5. انسخ المفتاح واكتبه في لوحة التحكم.

المفتاح زي الباسورد: ما تبعتوش لحد وما تحطوش في أي ملف. لو اتسرب، امسحه من GitHub واعمل غيره.
