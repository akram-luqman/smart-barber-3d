<div align="center">

![SMART BARBER 3D](docs/images/01.png)

# 💈 SMART BARBER 3D
### مشروع بحثي وتعليمي في الذكاء الاصطناعي والحلاقة ثلاثية الأبعاد
**Computer Vision (CV) · Deep Learning (DL) · 3D Head Reconstruction · Flutter · PyTorch**

[![Project Type](https://img.shields.io/badge/Project-Research%20%26%20Education-00E5BE?style=for-the-badge&logo=bookstack&logoColor=0F1115)](#-1-نظرة-عامة-overview)
[![Mobile App](https://img.shields.io/badge/Mobile-Flutter%20%7C%20Android-02569B?style=for-the-badge&logo=flutter&logoColor=white)](#-8-تطبيق-الهاتف-flutter-android-app)
[![AI Lab](https://img.shields.io/badge/AI%20Lab-PyTorch%20%7C%20Jupyter-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)](#-7-التدريب-والتجارب-jupyter--pytorch)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](#-15-مواصفات-بيئة-التطوير-dev-environment)
[![3D Format](https://img.shields.io/badge/3D%20Assets-GLB%20%7C%20glTF-D4AF37?style=for-the-badge&logo=opengl&logoColor=0F1115)](#-4-معمارية-النظام-system-architecture)

**من الصور متعددة الزوايا (Multi-View Images) إلى مجسم رأس ثلاثي الأبعاد (3D Head Mesh) وتجربة Grooming Studio تفاعلية.**

![SMART BARBER 3D](docs/images/02.png)

[📌 نظرة عامة](#-1-نظرة-عامة-overview) ·
[🎨 الهوية البصرية](#-2-الهوية-البصرية-google-stitch-ui) ·
[🖼️ معرض التصاميم](#️-3-معرض-المشروع-والرسوم-التوضيحية) ·
[🏗️ المعمارية](#️-4-معمارية-النظام-system-architecture) ·
[🧠 النماذج](#-5-النماذج-والمكتبات-models--repositories) ·
[🗃️ البيانات](#️-6-مجموعات-البيانات-datasets) ·
[🧪 التدريب](#-7-التدريب-والتجارب-jupyter--pytorch) ·
[🚀 التشغيل](#-11-دليل-التشغيل-والمشروع-الحالي)

</div>

---

## 📌 1. نظرة عامة (Overview)

يُعتبر **SMART BARBER 3D** مشروع جامعي بحثي وتعليمي يدرس التكامل العملي بين **الرؤية الحاسوبية - Computer Vision (CV)**، و**التعلم العميق - Deep Learning (DL)**، و**المعالجة متعددة الزوايا (Multi-View Processing)**، و**إعادة بناء الرأس ثلاثي الأبعاد (3D Head Reconstruction)**، وتطبيقات الهواتف الذكية عبر **Flutter**.

يهدف المشروع إلى بناء خط معالجة متكامل (`End-to-End Pipeline`) يبدأ بالتقاط صور أو فيديو للرأس من زوايا متعددة، مروراً بفحص جودة الإطارات (`IQA`)، واستخراج معالم الوجه (`Landmarks`)، وتقدير زاوية الرأس (`Head Pose`)، وتقسيم الشعر واللحية (`Segmentation`)، وصولاً إلى بناء مجسم ثلاثي الأبعاد (`3D Mesh`) وتغشيته (`Texture Mapping`) لتجربة قصات الشعر واللحية والشارب داخل استوديو تفاعلي (`Grooming Studio`).

> ⚠️ **مبدأ النزاهة العلمية (Research Integrity):**
> وجود شبكة معالم وجه (`Face Mesh`) مكوّنة من `478` نقطة لا يعني بناء مجسم رأس كامل (`Full Head Geometry`)، ولا يمكن استعادة مؤخرة الرأس من صورة أمامية واحدة. يجب دائماً الفصل المنهجي بين المناطق المرصودة (`Observed`) والمقدّرة (`Estimated`) والمستكملة بقالب (`Template-Completed`)، وعدم نشر أي مقاييس دقة (`Metrics`) إلا بعد تنفيذ التجارب وتوثيقها فعلياً.

![SMART BARBER 3D](docs/images/03.png)

### 🎯 الأهداف البحثية والتقنية (Research Objectives)

* 📸 **Multi-View Capture:** تصميم تجربة تصوير موجهة (`Guided Capture`) لالتقاط الرأس من زوايا متعددة.
* 🔍 **Image Quality Assessment (IQA):** تقييم الوضوح (`Blur`)، الإضاءة (`Illumination`)، التمركز (`Alignment`)، والحجب (`Occlusion`).
* 📍 **Face Detection & Landmarks:** كشف الوجه واستخراج النقاط المرجعية ثلاثية الأبعاد (`3D Landmarks`).
* 🧭 **Head Pose Estimation:** حساب زوايا الدوران (`Yaw / Pitch / Roll`) لضمان تغطية الزوايا المطلوبة.
* ✂️ **Face & Hair Parsing:** تقسيم مناطق البشرة، الشعر (`Hair`)، اللحية (`Beard`)، والشارب (`Mustache`).
* 🧊 **3D Reconstruction:** مقارنة نماذج إعادة بناء الوجه والرأس ثلاثي الأبعاد ودمج المشاهد (`Multi-View Fusion`).
* 🎨 **Texture & GLB Export:** دمج الخامات وتصدير المجسم بصيغة `GLB / glTF` خفيفة للعرض على الهواتف.
* 💈 **Interactive Grooming Studio:** محاكاة قصات الشعر واللحية والشارب محلياً على جهاز المستخدم.

---

## 🎨 2. الهوية البصرية (Google Stitch UI)

![SMART BARBER 3D](docs/images/04.png)

### 🎨 لوحة الألوان المعتمدة (Design Tokens)

| الدور البصري (Role) | الاسم (Token Name) | القيمة (Hex) | الاستخدام (Usage) |
| :--- | :--- | :---: | :--- |
| خلفية التطبيق الأساسية (`Canvas`) | **Deep Obsidian** | `#0F1115` | الخلفية الرئيسية لجميع الشاشات |
| سطح البطاقات (`Surface Low`) | **Charcoal** | `#161A22` | حاويات المحتوى والبطاقات الثانوية |
| سطح مرتفع (`Surface Elevated`) | **Dark Slate** | `#1E232E` | القوائم المنبثقة وأشرطة الأدوات |
| اللون الأساسي (`Primary`) | **Neon Turquoise** | `#00E5BE` | الأزرار النشطة ومؤشرات المسح ثلاثي الأبعاد |
| توهج التفاعل (`Primary Glow`) | **Turquoise Glow** | `#6FFFDB` | الإضاءة المحيطة بحواف المسح (`Scan Halo`) |
| اللون الثانوي (`Secondary`) | **Champagne Gold** | `#D4AF37` | الشارات المميزة وعناصر التخصيص الفاخرة |
| النص الرئيسي (`Text Primary`) | **Off White** | `#F8FAFC` | العناوين والنصوص الأساسية |
| النص الثانوي (`Text Secondary`) | **Muted Mint Gray** | `#B9CAC3` | الأوصاف والقيم التوضيحية |
| حدود البطاقات (`Border`) | **Slate Border** | `#2D3748` | الفواصل الدقيقة والحدود (`1px`) |

![SMART BARBER 3D](docs/images/05.png)

### ✍️ الخطوط والأشكال (Typography & Geometry)

* **الخط العربي (`RTL`):** `IBM Plex Sans Arabic` للنصوص والقوائم والواجهات.
* **الخط التقني (`LTR`):** `Space Grotesk` للأرقام، الزوايا (`Yaw/Pitch/Roll`)، والمصطلحات الهندسية.
* **الحواف والزوايا:** زوايا مستديرة (`Border Radius`) تتراوح بين `16px` و `24px` للبطاقات الرئيسية.
* **التوطين (`Localization`):** دعم افتراضي للغة العربية (`RTL`) مع تبديل سلس إلى الإنجليزية (`LTR`).

---

## 🖼️ 3. معرض المشروع والرسوم التوضيحية

توضح الرسوم المعمارية التالية تدفق البيانات من لحظة التقاط الصور وحتى المعاينة ثلاثية الأبعاد على الهاتف:

![SMART BARBER 3D](docs/images/06.PNG)

![SMART BARBER 3D](docs/images/07.PNG)

---

## 🏗️ 4. معمارية النظام (System Architecture)

![SMART BARBER 3D](docs/images/08.png)

ينقسم النظام إلى أربعة مكونات مستقلة وقابلة للتكامل (`Modular Architecture`):

| المكون (Component) | التقنيات (Tech Stack) | المسؤولية الأساسية (Core Responsibility) |
| :--- | :--- | :--- |
| 📱 **تطبيق Android** | `Flutter` · `Dart` · `ModelViewer` | واجهة المستخدم، التصوير الموجه، فحص الجودة، وعرض مجسمات `GLB` محلياً |
| 🧠 **مختبر الذكاء الاصطناعي** | `Python 3.12` · `PyTorch` · `Jupyter` | معالجة البيانات، التدريب، التقييم الهندسي، وتصدير النماذج (`ONNX / TFLite`) |
| 🖥️ **المختبر التفاعلي** | `Streamlit` · `Open3D` · `Plotly` | بيئة تجارب سريعة لاختبار الصور والفيديو ومعاينة الشبكات ثلاثية الأبعاد |
| 🔌 **الخادم الاختياري** | `FastAPI` · `Uvicorn` | واجهات برمجية (`REST API`) لربط المختبر أو تنفيذ المهام الثقيلة عن بُعد |

![SMART BARBER 3D](docs/images/09.PNG)

### ⚡ مبدأ التنفيذ المحلي أولاً (`On-Device First`)

1. **العمليات المحلية (`On-Device`):** التصوير، حفظ الجلسات، عرض المجسم ثلاثي الأبعاد، وتبديل قصات الشعر واللحية تعمل **محلياً بالكامل** على الهاتف دون الحاجة لاتصال دائم بالخادم.
2. **العمليات البحثية (`Off-Device / AI Lab`):** التدريب (`Training`) ومقارنة نماذج إعادة البناء الثقيلة (`DECA / MICA`) تتم في بيئة `Python / PyTorch` على الحاسوب.

### 🔁 خط معالجة إعادة البناء (`13-Stage Reconstruction Pipeline`)

![SMART BARBER 3D](docs/images/10.PNG)

```text
[1. Image Acquisition] ──▶ [2. Frame Extraction] ──▶ [3. Quality Assessment (IQA)]
                                                                 │
                                                                 ▼
[6. Head Pose (Y/P/R)] ◀── [5. 3D Landmarks (478)] ◀── [4. Face Detection]
          │
          ▼
[7. Face & Hair Parsing] ──▶ [8. Multi-View Alignment] ──▶ [9. 3D Geometry Estimation]
                                                                       │
                                                                       ▼
[12. GLB/glTF Export] ◀── [11. Texture Mapping] ◀── [10. Mesh Refinement]
          │
          ▼
[13. Flutter Android 3D Rendering & Grooming Studio]
```

---

## 🧠 5. النماذج والمكتبات (Models & Repositories)

قائمة النماذج والأدوات البحثية المعتمدة كمرشحين (`Research Candidates`) في مسار التطوير:

| المهمة (Task) | النموذج / المكتبة | الدور في المشروع | الترخيص والملاحظات |
| :--- | :--- | :--- | :--- |
| **Face Landmarks** | [MediaPipe Face Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker) | استخراج `478` نقطة ثلاثية الأبعاد و`Blendshapes` | Apache 2.0 (مناسب للهواتف) |
| **Face Analysis** | [InsightFace](https://github.com/deepinsight/insightface) | كشف الوجه ومحاذاة المعالم (`Alignment`) | راجع رخصة الأوزان قبل الاستخدام |
| **Face Parsing** | [face-parsing.PyTorch](https://github.com/zllrunning/face-parsing.PyTorch) | تقسيم مكونات الوجه والشعر (`19 Classes`) | بحثي مفتوح المصدر |
| **Segmentation** | [Segment Anything (SAM)](https://github.com/facebookresearch/segment-anything) | توليد أقنعة (`Masks`) دقيقة لتجهيز البيانات | Apache 2.0 |
| **3D Face** | [DECA](https://github.com/YadiraF/DECA) | إعادة بناء هندسة الوجه والتفاصيل التعبيرية | للاستخدام البحثي غير التجاري فقط |
| **Metric 3D Face** | [MICA](https://github.com/Zielon/MICA) | تقدير أبعاد الوجه المترية (`Metric Shape`) | يتطلب التسجيل في `FLAME` |
| **Parametric Head** | [FLAME](https://flame.is.tue.mpg.de/) | النموذج الإحصائي البارامتري للرأس والوجه | يتطلب موافقة أكاديمية رسمية |
| **3D Processing** | [Open3D](https://github.com/isl-org/Open3D) | معالجة السحب النقطية (`Point Clouds`) والمجسمات | MIT License |
| **Mesh Utilities** | [trimesh](https://github.com/mikedh/trimesh) | فحص المجسمات وتصدير `GLB / glTF` | MIT License |

### ⬇️ خطوات الحصول على النماذج وتشغيلها (`Model Acquisition`)

#### 1️⃣ نموذج MediaPipe Face Landmarker (جاهز للعمل الفوري)

```powershell
# إنشاء مجلد النماذج وتنزيل حزمة MediaPipe الرسمية
New-Item -ItemType Directory -Force .\assets\models\mediapipe | Out-Null
Invoke-WebRequest `
  -Uri "https://storage.googleapis.com/mediapipe-models/face_landmarker/face_landmarker/float16/1/face_landmarker.task" `
  -OutFile ".\assets\models\mediapipe\face_landmarker.task"

# التحقق من البصمة الرقمية للملف
Get-FileHash .\assets\models\mediapipe\face_landmarker.task -Algorithm SHA256
```

**كود اختبار سريع (`Python`):**

```python
import mediapipe as mp

BaseOptions = mp.tasks.BaseOptions
FaceLandmarker = mp.tasks.vision.FaceLandmarker
Options = mp.tasks.vision.FaceLandmarkerOptions
RunningMode = mp.tasks.vision.RunningMode

options = Options(
    base_options=BaseOptions(model_asset_path="assets/models/mediapipe/face_landmarker.task"),
    running_mode=RunningMode.IMAGE,
    num_faces=1,
    output_face_blendshapes=True,
)

with FaceLandmarker.create_from_options(options) as landmarker:
    image = mp.Image.create_from_file("sample.jpg")
    result = landmarker.detect(image)
    print("Detected faces:", len(result.face_landmarks))
    if result.face_landmarks:
        print("Total 3D Landmarks:", len(result.face_landmarks[0]))
```

#### 2️⃣ نموذج DECA (بيئة بحثية معزولة)

```powershell
git clone https://github.com/YadiraF/DECA.git external/DECA
cd external/DECA
# اتبع تعليمات fetch_data.sh في مستودع DECA الرسمي لتنزيل الأوزان
python demos/demo_reconstruct.py -i TestSamples/examples --saveDepth True --saveObj True
```
> 💡 **ملاحظة:** يُنصح بعزل بيئة `DECA` في `Virtual Environment` منفصل عن `Python 3.12` لتجنب تعارض إصدارات `PyTorch` القديمة.

#### 3️⃣ نموذج MICA + FLAME

```powershell
git clone https://github.com/Zielon/MICA.git external/MICA
cd external/MICA
```
1. سجّل في [بوابة FLAME الرسمية](https://flame.is.tue.mpg.de/) ووافق على اتفاقية البحث الأكاديمي.
2. نزّل ملفات `FLAME2020` وأوزان `MICA` وضعها في المسار المحدد داخل توثيق المستودع.

---

## 🗃️ 6. مجموعات البيانات (Datasets)

> 🔒 **تنبيه قانوني:** لا ترفع أي بيانات صور وجوه إلى المستودع العام (`GitHub`). التزم بشروط الاستخدام الأكاديمي (`Non-Commercial Research`) لكل مجموعة بيانات.

| مجموعة البيانات (Dataset) | الحجم والمحتوى (Size & Content) | المهمة (Task) | الرابط الرسمي والترخيص |
| :--- | :--- | :--- | :--- |
| **CelebAMask-HQ** | `30,000` صورة عالية الدقة + `19` فئة قناع (`Masks`) | Face & Hair Parsing | [الموقع الرسمي](https://mmlab.ie.cuhk.edu.hk/projects/CelebA/CelebAMask_HQ.html) (أكاديمي غير تجاري) |
| **CelebA** | `202,599` صورة لـ `10,177` هوية + `40` سمة | Face Detection & Attributes | [الموقع الرسمي](https://mmlab.ie.cuhk.edu.hk/projects/CelebA.html) (أكاديمي غير تجاري) |
| **WFLW** | `10,000` صورة مع `98` نقطة مرجعية دقيقة | Landmark Detection | [صفحة المشروع](https://wywu.github.io/projects/LAB/WFLW.html) (راجع شروط الاستخدام) |
| **FaceScape** | `16,940` مجسم ثلاثي الأبعاد + `400,000+` صورة متعددة الزوايا | Multi-View 3D Reconstruction | [صفحة المشروع](https://nju-3dv.github.io/projects/FaceScape/) (يتطلب توقيع اتفاقية) |
| **NoW Benchmark** | `2,054` صورة لـ `100` شخص مع مسوح رأس ليزرية | 3D Reconstruction Evaluation | [الموقع الرسمي](https://now.is.tue.mpg.de/) (تسجيل أكاديمي) |
| **Florence 3D (MICA)** | مسوح ثلاثية الأبعاد لـ `~2,300` شخص | Metric 3D Face | [صفحة الموارد](https://micc.unifi.it/resources/datasets/florence-3d-faces/) (غير تجاري) |

### 📂 تنظيم البيانات القياسي (`Data Governance`)

* احتفظ بالبيانات الخام في `datasets/raw/` دون أي تعديل.
* قسّم البيانات (`Train / Val / Test`) **حسب الهوية (`Subject-Disjoint Split`)** لمنع تسرب البيانات (`Data Leakage`).
* احفظ بصمة الإصدار (`SHA256`) في `datasets/metadata/`.

---

## 🧪 7. التدريب والتجارب (Jupyter & PyTorch)

نعتمد منهجية **Pretrained Baselines First**، حيث نقيّم النماذج المدربة مسبقاً أولاً، ثم ننفذ `Fine-Tuning` عند توفر بيانات مخصصة.

### 📓 خطة دفاتر التجارب (`Jupyter Notebooks Plan`)

| الدفتر (Notebook) | المهمة البحثية (Task) | مقاييس التقييم (Evaluation Metrics) |
| :--- | :--- | :--- |
| `01_face_detection.ipynb` | كشف الوجه (`Face Detection`) | `Precision`, `Recall`, `AP` |
| `02_face_landmarks.ipynb` | استخراج المعالم (`Landmarks`) | `NME` (Normalized Mean Error), `Failure Rate` |
| `03_head_pose.ipynb` | تقدير اتجاه الرأس (`Head Pose`) | `MAE` لزوايا `Yaw / Pitch / Roll` |
| `04_face_parsing.ipynb` | تقسيم الوجه (`Face Parsing`) | `mIoU`, `Dice Score` |
| `05_hair_segmentation.ipynb` | عزل الشعر واللحية (`Hair/Beard Seg`) | `IoU`, `Boundary F1-Score` |
| `06_multiview_quality.ipynb` | فحص جودة وتغطية الزوايا (`IQA`) | `Valid Frame Ratio`, `Angular Coverage` |
| `07_3d_face_reconstruction.ipynb` | مقارنة نماذج إعادة البناء (`DECA vs MICA`) | `Chamfer Distance`, `Point-to-Surface (mm)` |
| `08_texture_mapping.ipynb` | إسقاط الخامات (`UV Texture Mapping`) | `Texture Coverage`, `Seam Inspection` |
| `09_mesh_validation.ipynb` | فحص سلامة الشبكة (`Mesh Quality`) | `Manifold Check`, `Normals`, `Watertightness` |
| `10_mobile_export.ipynb` | التصدير والمطابقة (`ONNX / TFLite Parity`) | `Max Output Diff`, `Inference Latency (ms)` |

### ⚙️ إعداد بيئة التدريب (`AI Lab Setup`)

```powershell
py -3.12 -m venv ai_lab\.venv
.\ai_lab\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip

# تثبيت PyTorch (اختر نسخة CUDA المتوافقة مع كرت الشاشة أو CPU)
pip install torch torchvision torchaudio
pip install jupyterlab opencv-python numpy pandas scikit-learn matplotlib
pip install albumentations timm onnx onnxruntime open3d trimesh

# تشغيل مختبر Jupyter
jupyter lab ai_lab\notebooks
```

### 🔄 دورة حياة التدريب (`10-Step ML Lifecycle`)

1. `EDA` (استكشاف البيانات) ➔ 2. `Preprocessing` (التجهيز) ➔ 3. `Subject Split` (التقسيم حسب الشخص) ➔ 4. `Augmentation` (التوسيع) ➔ 5. `Baseline Eval` (تقييم الأساس) ➔ 6. `Fine-Tuning` (الضبط الدقيق) ➔ 7. `Validation` (التحقق) ➔ 8. `Final Test` (الاختبار النهائي) ➔ 9. `ONNX/TFLite Export` (التصدير) ➔ 10. `Parity Check` (مطابقة الدقة).

---

## 📱 8. تطبيق الهاتف (Flutter Android App)

### الوظائف المستهدفة داخل التطبيق

* 👤 **Local Profile:** إدارة ملفات المستخدمين محلياً دون الحاجة لتسجيل دخول سحابي.
* 🎥 **Smart Capture:** دليل بصري تفاعلي لتوجيه المستخدم لالتقاط زوايا الوجه (`Front, Left, Right, Up, Down`).
* 🛡️ **On-Device Quality Gate:** رفض الإطارات المهتزة أو المظلمة تلقائياً قبل المعالجة.
* 🧊 **Interactive 3D Viewer:** عرض مجسم الرأس بصيغة `GLB` مع دعم التكبير والتدوير والإضاءة.
* ✂️ **Grooming Catalog:** تجربة قصات الشعر (`Hairstyles`)، اللحى (`Beards`)، والشوارب (`Mustaches`) وحفظ المقارنات.

```powershell
cd android_app
flutter pub get
flutter analyze
flutter test
flutter run
```

---

## 🖥️ 9. مختبر Streamlit التفاعلي (Streamlit Research Lab)

واجهة تجارب بصرية سريعة على الحاسوب لاختبار الخوارزميات وعرض المجسمات:

```powershell
py -3.12 -m venv streamlit_lab\.venv
.\streamlit_lab\.venv\Scripts\Activate.ps1
pip install -r streamlit_lab\requirements.txt
streamlit run streamlit_lab\app\Home.py
```

---

## 🔌 10. خادم FastAPI الاختياري (Backend API)

يُستخدم لتوفير خدمات المعالجة الثقيلة أو الربط البرمجي أثناء التطوير:

```powershell
py -3.12 -m venv backend\.venv
.\backend\.venv\Scripts\Activate.ps1
pip install -r backend\requirements.txt
uvicorn app.main:app --app-dir backend --host 127.0.0.1 --port 8000 --reload
```

* **وثائق التفاعل (`Swagger UI`):** `http://127.0.0.1:8000/docs`
* **مخطط (`OpenAPI JSON`):** `http://127.0.0.1:8000/openapi.json`

---

## 🚀 11. دليل التشغيل والمشروع الحالي

* **سيتم تحديثه عند رفع المشاريع**.


---

## 🔐 12. الخصوصية والأمان (Privacy & Security)

* تخزين جميع الصور والمجسمات في **مساحة التطبيق الخاصة (`App Private Storage`)**.
* حظر رفع أي صور شخصية أو بيانات بيومترية (`Biometric Data`) إلى مستودعات الكود.
* عدم تسجيل أي بيانات حساسة داخل ملفات السجلات (`Logs`).
* توفير خيار الحذف الفوري والكامل (`Instant Purge`) لجميع جلسات المسح.

![SMART BARBER 3D](docs/images/11.PNG)

---

## 📊 13. بروتوكول التقييم العلمي (Evaluation Protocol)

لضمان قابلية إعادة الإنتاج (`Reproducibility`)، يتم توثيق كل تجربة بالبيانات التالية:
`Dataset Version` · `Subject Split ID` · `Random Seed` · `Model Config (YAML)` · `Checkpoint SHA256` · `Hardware Specs` · `Latency (ms)` · `RAM Usage (MB)`.

![SMART BARBER 3D](docs/images/12.PNG)

---

## 🧱 14. هيكل المستودع المستهدف (Target Structure)

```text
SMART_BARBER_3D/
├── android_app/                # تطبيق Flutter لنظام Android
├── ai_lab/                     # مختبر التدريب والتجارب (PyTorch & Jupyter)
│   ├── notebooks/              # دفاتر التجارب الـ 10
│   ├── src/                    # وحدات المعالجة والتدريب والتصدير
│   ├── configs/                # ملفات إعدادات YAML
│   ├── checkpoints/            # أوزان النماذج المدربة (مستبعدة من Git)
│   └── exports/                # النماذج المصدرة (ONNX / TFLite)
├── streamlit_lab/              # المختبر التفاعلي السريع
├── backend/                    # خادم FastAPI الاختياري
├── datasets/                   # البيانات الخام والمعالجة (مستبعدة من Git)
├── assets/              # الأصول المشتركة والقوالب ثلاثية الأبعاد
│   ├── models/                 # نماذج جاهزة مثل MediaPipe
│   ├── 3d_templates/           # قوالب الرأس الأساسية
│   └── grooming_catalog/       # كتالوج الشعر واللحية والشارب (GLB)
├── docs/images/              # الصور والرسوم التوضيحية للوثائق
├── docs/                       # التوثيق الأكاديمي والتقارير
├── .gitignore
├── LICENSE
└── README.md
```
---

## 🧾 15. مصفوفة حالة التنفيذ (Implementation Status)

تُستخدم الحالات المعيارية التالية لتتبع التقدم الفعلي في تقارير المشروع:

* 🟢 `Implemented` — تم تنفيذ الكود الأساسي.
* ✅ `Tested Successfully` — تم الاختبار والتحقق من النتائج.
* 🟡 `Partially Implemented` — تنفيذ جزئي أو واجهة أولية (`Prototype`).
* ⚪ `Not Implemented` — مخطط له في المعمارية ولم يُنفذ بعد.
* 🔴 `Blocked` — متوقف بسبب عائق تقني أو ترخيص بيانات.

---

## 📚 16. المراجع الرسمية (References)

* [MediaPipe Face Landmarker — Google AI Edge](https://developers.google.com/edge/mediapipe/solutions/vision/face_landmarker)
* [DECA: Detailed Expression Capture and Animation](https://github.com/YadiraF/DECA)
* [MICA: Towards Metrical Reconstruction of Human Faces](https://github.com/Zielon/MICA)
* [FLAME: Faces Learned with an Articulated Model and Expressions](https://flame.is.tue.mpg.de/)
* [FaceScape: 3D Facial Dataset & Benchmark](https://nju-3dv.github.io/projects/FaceScape/)
* [CelebAMask-HQ Dataset](https://mmlab.ie.cuhk.edu.hk/projects/CelebA/CelebAMask_HQ.html)
* [glTF 2.0 / GLB Specification — Khronos Group](https://www.khronos.org/gltf/)

---

## 📄 17. الترخيص (License)

يخضع الكود البرمجي الخاص بالمشروع للترخيص المعتمد في ملف `LICENSE`، مع الالتزام التام بشروط التراخيص الأكاديمية وغير التجارية للنماذج ومجموعات البيانات الخارجية (`DECA`, `FLAME`, `FaceScape`, `CelebAMask-HQ`).

---

<div align="center">

**💈 SMART BARBER 3D**
*Capture · Analyze · Reconstruct · Customize*
**مشروع بحثي وتعليمي قابل للتطوير والتحقق العلمي**

![SMART BARBER 3D](docs/images/13.png)

</div>