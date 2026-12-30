# ДЗ 2 · FashionMNIST

[Условие](../itmo_dl_course_hw_2.md) · [Ноутбук с результатами](hw_2.ipynb) · [Открыть в Colab](https://colab.research.google.com/github/alenapugacheva/itmo_dl_course/blob/hw_2/HW/hw_2/hw_2.ipynb)

Для локального запуска подходит Python 3.12. В отдельном окружении установить зависимости командой `python -m pip install -r requirements.txt`, открыть ноутбук в Jupyter с этим окружением и выполнить все ячейки. При первом запуске нужен доступ к GitHub для загрузки FashionMNIST. В Colab используются предустановленные PyTorch и torchvision.

Веса лучшей эпохи и события TensorBoard сохраняются в `logs/fashion/version_*/`. Интерактивные графики доступны через флаг `SHOW_TENSORBOARD` в последней ячейке или через `tensorboard --logdir logs/fashion`. Графики из логов также сохранены в ноутбуке.

Контрольный запуск на CPU с seed 42 дал macro F1 0.9004 и macro ROC AUC 0.9929 на официальном тесте. При смене устройства или версий библиотек результаты могут отличаться.
