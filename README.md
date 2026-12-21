# مختبر أنظمة التوصية الذكية | AI Recommender System Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة ذكاء اصطناعي | AI Engineering

🔗 المعاينة الحية / Live preview: https://murtaza-omr.github.io/ai-recommender-system-lab/
📦 المستودع / Repository: https://github.com/Murtaza-omr/ai-recommender-system-lab

## بالعربية

مختبر حقيقي لأنظمة التوصية يعمل بالكامل في المتصفح، مثل أنظمة Netflix وSpotify لكن بالعربية وبشفافية كاملة — فكرة منتشرة في أمريكا وأوروبا ونادرة في الشرق الأوسط.

### الميزات الحقيقية
- **4 نماذج توصية حقيقية**: متوسط عام (خط أساس)، شعبية (متوسط عنصر مُنكمش)، تصفية تعاونية بين العناصر بتشابه جيب التمام المعدّل (Adjusted Cosine Item-Item CF)، وتحليل مصفوفات بـ SGD (Matrix Factorization) بعوامل كامنة وانحيازات قابلة للضبط.
- **تقييم صادق**: تقسيم 80/20 ببذرة ثابتة، وقياس RMSE وMAE وPrecision@5 وRecall@5 على بيانات محتجزة لم يرها النموذج.
- **لوحة تحكم بارزة**: مستخدمون/عناصر/تقييمات/متوسط/تفرّق مصفوفة/أفضل RMSE، مع رسم توزيع التقييمات ومنحنى تدريب حقيقي لكل دورة.
- **بياناتك أنت**: عينة أفلام للتجربة، أو لصق/رفع CSV بصيغة `user_id,item_id,rating,item_title`، أو إضافة تقييمات يدوياً. كل الحساب محلي؛ لا تُرسل بياناتك لأي خادم.
- **مشكلة البداية الباردة بصراحة**: المستخدم بلا تقييمات يحصل على الأكثر شعبية مع تنبيه واضح، لا تخصيص مزيّف.
- **تصدير حقيقي**: البيانات CSV، النموذج المدرّب JSON (عوامل كامنة وانحيازات)، التوصيات CSV.
- **صابونة AI** داخل المشروع: كرة حمراء بعينين تتبعان المؤشر، تجيب عن أسئلة المشروع وبياناتك الحالية محلياً، والأسئلة العامة عبر موقع صابونة — دون أي مفتاح API منك.
- ثنائي اللغة عربي RTL / إنجليزي LTR بالكامل، تصميم زجاجي حديث متحرك، يعمل على الهاتف.

### طريقة الاستخدام
1. افتح رابط المعاينة — عينة الأفلام محمّلة جاهزة ولوحة التحكم حيّة فوراً.
2. أو الصق/ارفع CSV بتقييماتك، أو أضف تقييماً يدوياً.
3. اضبط العوامل الكامنة والدورات ومعدل التعلم والتنظيم إن أردت.
4. اضغط «درّب وقارن النماذج» وقارن RMSE/MAE/Precision@5 على الاختبار المحتجَز.
5. اختر مستخدماً ونموذجاً واضغط «اعرض التوصيات» (جرّب `new_user` لترى البداية الباردة).
6. صدّر البيانات أو النموذج أو التوصيات من قسم التصدير.

## English

A real recommender-systems lab that runs entirely in your browser, like Netflix and Spotify systems but in Arabic and English with full transparency — common in the US and Europe, rare in the Middle East.

### Real features
- **4 real recommender models**: global-mean baseline, popularity (shrunk item mean), item-item collaborative filtering with adjusted cosine similarity, and matrix factorization trained by SGD with tunable latent factors and biases.
- **Honest evaluation**: fixed-seed 80/20 split, RMSE, MAE, Precision@5 and Recall@5 measured on held-out data the model never saw.
- **Prominent dashboard**: users/items/ratings/mean/matrix sparsity/best RMSE, rating-distribution chart, and a real per-epoch training curve.
- **Your own data**: sample movie ratings, paste/upload CSV (`user_id,item_id,rating,item_title`), or add ratings manually. All computation is local; your data is never sent to a server.
- **Honest cold start**: a user with no ratings gets popularity with a clear notice, not fake personalization.
- **Real export**: data CSV, trained model JSON (latent factors and biases), recommendations CSV.
- **Sabouna AI** inside the project: a red ball whose eyes follow your pointer, answering project and live-data questions locally, general questions via the Sabouna site — with no API key from you.
- Fully bilingual Arabic RTL / English LTR, modern animated glass design, mobile friendly.

### How to use
1. Open the live preview — sample movies are loaded and the dashboard is alive immediately.
2. Or paste/upload your own ratings CSV, or add a rating manually.
3. Optionally tune latent factors, epochs, learning rate and regularization.
4. Press “Train & compare models” and compare RMSE/MAE/Precision@5 on the held-out test set.
5. Pick a user and model, press “Show recommendations” (try `new_user` for cold start).
6. Export the data, model, or recommendations.

## التواصل / Contact

- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)
- Platform: https://murtaza-omr.github.io/

**المبرمج مرتضى / Programmer Mortada**
