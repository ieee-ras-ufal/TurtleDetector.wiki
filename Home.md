# Progressos do projeto

## Análise da base de dados contida no Kaggle

[link do kaggle](https://www.kaggle.com/kmldas/sea-turtles-in-drone-imagery/version/1)

Percebeu-se que essa base de dados não se faz interessante para o prosseguimento do projeto. Isso se deu devido ao fato da mesma apresentar poucas imagens que contenham imagens com tartarugas, além de apresentar uma coloração estranha nas imagens que capturam partes do litoral, como pode ser visto abaixo:

![](https://storage.googleapis.com/kagglesdsdata/datasets/735529/1275759/duke_turtles/duke_turtles/20150807cr5mainnestingbeachsouthlane_20150807_234044_to_20150807_234511/20150807cr5mainnestingbeachsouthlane_20150807_234044_IMG_5713_NIR.jpg?X-Goog-Algorithm=GOOG4-RSA-SHA256&X-Goog-Credential=databundle-worker-v2%40kaggle-161607.iam.gserviceaccount.com%2F20210730%2Fauto%2Fstorage%2Fgoog4_request&X-Goog-Date=20210730T192251Z&X-Goog-Expires=345599&X-Goog-SignedHeaders=host&X-Goog-Signature=ac58facdff6c3f36923f1a796a5ebf5c9afc44c1974c5dc6c3586cbcde4582c0f629f972f29452078ed027db91bfcd35ed55c8afa347ea10675d70d6358579a04c6e0ad51c13fe1e3844d4c17deb5c83f6c65774fa4c21786a117553a2b679c57273c80e4193033846b7d47b21a922b34854a32c5c4b9f8c6e7b2d63d8c5c338b28a6815b5a31a5605ea9caddb5732f9ecb049828a469d113e51edea682e2fc17dc99b3ab6874d610a1602d021d16f570b3bc88cd6df5043d18c20777caff11895e020c9ad39a9b6778699c837e82f4d4ff68b733d8184f72f4ae0aa2917ab4fe1d75f86a554731cff0348331fa2ed3311b087247cb2e2c9b90721b25520dfa9)

## Base de dados obtida a partir do uso de Drones

Foram coletadas imagens a partir do voo de drones sobre o mar, visando registrar imagens que contenham embarcações e tartarugas. O drone contém uma câmera de alta resolução (>4000px).

[Link da base de dados](https://drive.google.com/drive/folders/17GnAHuw_v8hmKHprkiS6AGMcYXxarQ_A?usp=sharing)

## Desenvolvimento de um script que corte as imagens em subimagens

Devido ao fato das imagens obtidas pelo drone apresentarem uma alta resolução, fez-se necessário o recorte dessas imagens em subimagens, que apresentem uma resolução mais interessante para o treinamento de um modelo de redes neurais. Desta forma, foi elaborado um script capaz de recortar as imagens contidas em uma pasta a partir de um valor pré-definido de colunas e linhas, que são passados como parâmetro.