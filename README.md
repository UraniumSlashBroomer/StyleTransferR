# StyleTransferR

## Language
- [Русский](#russian)

- [English](#english)

---
## Russian:
Репозиторий, где я пробую повторить результаты работы о переносе стиля на фотографии.

**[Оригинальная статья на arXiv](https://arxiv.org/pdf/1508.06576)**

---

### Коротко о работе:
Есть 3 изображения:

- [Content изображение](#content-image)
- [Style изображение](#style-image) (с которого будем брать стиль)
- Случайный шум

Итоговый loss состоит из двух:
- Content loss - приближает случайный шум к исходному content изображению
- Style loss - перенимает стиль style изображения

[В результате получаем изображение с перенесенным стилем](#result)

Процесс повторения результатов в единственном ipynb ноутбуке.

--- 
## English:
A repository where I replicate the results of Neural Style Transfer - work related to style transfer.

**[Original paper on arXiv](https://arxiv.org/pdf/1508.06576)**

---

### Brief description of the work:
There are 3 images:

- [Content image](#content-image)
- [Style image](#style-image) (from which we will take the style)
- Random noise

The final loss consists of two components:
- Content loss - approximates the random noise to the original content image
- Style loss - adopts the style image

The [result is an image with the transferred style](#result)

Replicating the results in a single ipynb notebook.

---
### Images:

##### Content image:
<img width="368" height="368" alt="image" src="https://github.com/UraniumSlashBroomer/StyleTransferR/blob/main/content.jpg" />

##### Style image:
<img width="368" height="368" alt="image" src="https://github.com/UraniumSlashBroomer/StyleTransferR/blob/main/style_3.jpg" />

##### Result:
<img width="368" height="368" alt="image" src="https://github.com/user-attachments/assets/fa0adf23-4a05-447b-92d7-8fd2204bc651" />

