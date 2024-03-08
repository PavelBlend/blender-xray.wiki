
<br><br/>

# Операторы

<br><br/>

## Apply Shape
Применяет трансформации шейпа.

<br><br/>

## Fit Shape
Вписывает шейп в габариты вершин, которые привязаны к кости шейпа. Изменяется позиция и масштаб шейпа. Вращение не изменяется.

<br><br/>

## Axis Align Bounding Box
Изменяет позицию, вращение и масштаб, чтобы габариты шейпа совпадали с габаритами вершин, которые привязаны к кости шейпа и локальные оси шейпа совпадали с глобальными осями `X`, `Y`, `Z`.

<br><br/>

## Orient Bounding Box
Изменяет позицию, вращение и масштаб, чтобы шейп имел наименьший объём и габариты совпадали с габаритами вершин, которые привязаны к кости шейпа. Локальные оси шейпа могут быть направлены в любом направлении.

<br><br/>

## Apply Center
TODO

<br><br/>

## Align Center
TODO

<br><br/>

## Cancel
Отменяет редактирование шейпа. Трансформации шейпа возвращаются в исходные, которые были до редактирования.

<br><br/>

## Параметры
Операторы `Fit Shape`, `Axis Align Bounding Box`, `Orient Bounding Box` имеют общие параметры:

<br><br/>

### Mode
Режим работы оператора. Указывает метод вычисления трансформаций шейпа. Доступны три метода:
- `Fit` - используется в операторе `Fit Shape`.
- `Axis Align Bounding Box` - используется в операторе `Axis Align Bounding Box`.
- `Orient Bounding Box` - используется в операторе `Orient Bounding Box`.

<br><br/>

### Min Weight
Указывает минимальный вес вершины. Если вершина имеет вес меньше, чем данное значение, то она не будет использована для вычисления трансформаций шейпа. Пример работы параметра:

https://github-production-user-asset-6210df.s3.amazonaws.com/7983249/302047875-383c055e-fc0b-4c88-8d5b-67165053bfcf.mp4?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAVCODYLSA53PQK4ZA%2F20240203%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20240203T162421Z&X-Amz-Expires=300&X-Amz-Signature=6ffb610315dad9b4884c0f738579c9d69fd65a6a2e9f9908c31d01be2f42f8ec&X-Amz-SignedHeaders=host&actor_id=7983249&key_id=0&repo_id=20459902

<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
<br><br/>
