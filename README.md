# GAN на MNIST

Pet-проект по генеративным моделям: обучение классического GAN для синтеза изображений цифр MNIST.

## Что сделано

- Подготовка датасета MNIST для генеративного обучения.
- Реализация Generator и Discriminator на PyTorch.
- Совместное обучение GAN с визуальным контролем качества сэмплов.

## Стек

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- Jupyter Notebook

## Как запустить

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook nn_mnist_gan.ipynb
```

## Результаты

Получена базовая GAN-модель, генерирующая узнаваемые изображения цифр.

## Чему научился

- Балансировать обучение дискриминатора и генератора.
- Диагностировать нестабильность обучения GAN.

## Ограничения и что улучшить

- Добавить FID/IS-метрики и сравнение с DCGAN.

## Автор

Арсений Козлов - [github.com/ArseniyKoz](https://github.com/ArseniyKoz)


