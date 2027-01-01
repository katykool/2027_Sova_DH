## Форма
https://forms.yandex.ru/u/6b37c17ade8ec32e679f26f8/

## Яндекс --> Gephi
Конвертируй таблицу в нужный формат в [блокноте](https://github.com/katykool/2026_Sova_DH/blob/main/nets/2026_Sova_DH_social_networks.ipynb). Скачай файл .gexf из файлового хранилища блокнота Colab.

## Граф в Gephi Lite
1. **Загрузка**. Зайди на сайт https://lite.gephi.org/ (с VPN). Open a local file, выбери файл .gexf, созданный на предыдущем шаге. 
  <img width="603" height="320" alt="image" src="https://github.com/user-attachments/assets/44f2e5ed-07ad-4b90-a041-138175a757c7" />

3. **Layout**. В этом разделе настраивается расположение узлов. Вот некоторые из них:
    * ForceAtlas 2: Связанные узлы притягиваются, несвязанные отталкиваются. Хорош для выявления центров и сообществ.
         * Мы будем использовать его. Есть смысл использовать большую Gravity, чтобы граф был пошире. 
    * Circular:	Располагает все узлы по окружности.
    * Noverlap:	Раздвигает узлы, чтобы они не перекрывали друг друга.
  
4. **Appearance**. Тут можно менять внешний вид узлов и рёбер.
 
## Сообщества
Давайте цветом выделим сообщества. 
1. Metrics > Louvain community detection. Тогда к нашим данным добавится ещё одна колонка -- номер сообщества.
2. Appearance > Nodes > Color > modularityClass

## Разные другие метрики
* PageRank: я крутой, если я связан с крутыми узлами
* Betweenness centrality: я крутой, если через меня проходит много кратчайших путей
* Degree: я крутой, если я связан с огромным количеством узлов


## Публикация
Настрой в Gephi Lite всё, как ты хочешь. Положи в папку /nets/viz файл с графом, импортированным из Gephi в формате .gexf (Workpace > Export graph file).

Результат отобразится на https://katykool.github.io/2026_Sova_DH/
