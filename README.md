## Pretrained Backbone Weights (สำหรับเทรนโมเดล)

ลิงก์ดาวน์โหลดเดิมของ YOLACT หมดอายุแล้ว สามารถกดดาวน์โหลดไฟล์ weight สำรองจาก Hugging Face แล้วนำไปเก็บใน Google Drive ของโปรเจกต์ (`MyDrive/car_damage_project/` หรือ `yolact/weights/`):

| Backbone | ไฟล์ที่ต้องใช้ | ลิงก์ดาวน์โหลด | โฟลเดอร์ปลายทางใน Google Drive |
| :--- | :--- | :--- | :--- |
| ResNet101 | `resnet101_reducedfc.pth` | [Download](https://huggingface.co/dbolya/yolact-initial-weights/resolve/main/resnet101_reducedfc.pth) | `car_damage_project/` หรือ `yolact/weights/` |
| ResNet50 | `resnet50-19c8e357.pth` | [Download](https://huggingface.co/dbolya/yolact-initial-weights/resolve/main/resnet50-19c8e357.pth) | `car_damage_project/` หรือ `yolact/weights/` |
| Darknet53 | `darknet53.pth` | [Download](https://huggingface.co/dbolya/yolact-initial-weights/resolve/main/darknet53.pth) | `car_damage_project/` หรือ `yolact/weights/` |

หน้าคอลเลกชันรวม: https://huggingface.co/dbolya/yolact-initial-weights

## 📂 Model Weights, Datasets & Backup Files

เนื่องจากไฟล์โมเดล (`weights`), ชุดข้อมูล และไฟล์สำรอง (`.zip`) มีขนาดใหญ่เกินขีดจำกัดของ GitHub จึงจัดเก็บแยกไว้บน **Google Drive** แทน

[![Google Drive](https://img.shields.io/badge/Google%20Drive-Download%20Files-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://drive.google.com/drive/folders/1y1vY8DzpElMDvLxpX1E4Hat-nA86XLbJ)

### สิ่งที่อยู่ในโฟลเดอร์ Google Drive
| รายการ | คำอธิบาย |
| :--- | :--- |
| `Car-Parts-Segmentation/` | โฟลเดอร์ชุดข้อมูล / โค้ดส่วนแบ่งชิ้นส่วนรถยนต์ |
| `yolact/` | โฟลเดอร์โค้ดและไฟล์ตั้งค่าโมเดล YOLACT |
| `weights_backup_dec25/` | ไฟล์ weights / checkpoint ของโมเดล (สำรองข้อมูล Dec 2025) |
| `Car-Parts-Segmentation.zip` | ไฟล์บีบอัดสำรองของ `Car-Parts-Segmentation` |
| `yolact.zip` | ไฟล์บีบอัดสำรองของ `yolact` |

# Car Parts Dataset
**_Kitsuchart Pasupa, Phongsathorn Kittiworapanya, Napasin Hongngern & Kuntpong Woraratpanya_**

---

> 🎉**Release V.2** - We update the annotation of this data set for more coverage and consistencies.

This repository contains annotated data of car parts available for object detection and semantic segmentation tasks, appeared in the paper "[Evaluation of deep learning algorithms for semantic segmentation of car parts](https://link.springer.com/article/10.1007/s40747-021-00397-8)"

![Instance per category](doc_images/samples.webp)

## Details
- The data set contains 500 images of sedans, pickups and sports utility vehicles (SUVs).
- The annotations are contained in the format of COCO Dataset.
- The images of these vehicles were taken in multiple views (front, back and angled views).
- The images were anonymized, e.g., car license plate, faces.
- Each image was annotated by the 18 listed instance masks and bounding boxes:

`back_bumper`, `back_glass`, `back_left_door`, `back_left_light`, `back_right_door`, `back_right_light`, `front_bumper`, `front_glass`, `front_left_door`, `front_left_light`, `front_right_door`, `front_right_light`, `hood`, `left_mirror`, `right_mirror`, `tailgate`, `trunk` (of trucks and SUVs), and `wheel` (wheel and tire).

![Instance per category](doc_images/instance_per_cats_v2.png)

## How to use this data
- [Example (Python)](Example.ipynb)

## Citation
If this work is helpful in your research, please cite and star:
- Pasupa, K., Kittiworapanya, P., Hongngern, N., & Woraratpanya, K. (2021). Evaluation of deep learning algorithms for semantic segmentation of car parts. Complex & Intelligent Systems, 1–13. doi: [10.1007/s40747-021-00397-8](https://doi.org/10.1007/s40747-021-00397-8)

```bibtex
@article{DSMLR_Carparts,
	author = {Pasupa, Kitsuchart and Kittiworapanya, Phongsathorn and Hongngern, Napasin and Woraratpanya, Kuntpong},
	title = {{Evaluation of deep learning algorithms for semantic segmentation of car parts}},
	journal = {Complex {\&} Intelligent Systems},
	pages = {1--13},
	year = {2021},
	month = {May},
	issn = {2198-6053},
	publisher = {Springer International Publishing},
	doi = {10.1007/s40747-021-00397-8}
}
```
