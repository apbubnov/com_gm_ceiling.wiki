# class User

**->getDealerInfo($id = null)**
- _Описание:_ Возвращает значения таблицы dealer_info + к user добавляет значения из этой таблицы, то есть можно вызвать $user->dealer_components_margin
- _Возвращает:_ object [id, dealer_canvases_margin, dealer_components_margin, dealer_mounting_margin, gm_canvases_margin, gm_components_margin, gm_mounting_margin, dealer_id, discount, change_time, update_check]
- _Например:_ 
  - $user = JFactory::getUser();
  - $MarginCanvasesGM = $user->getDealerInfo()->gm_canvases_margin;
  - $MarginCanvasesGM = $user->gm_canvases_margin;


**->setDealerInfo($fields, $id = null)**
- _Описание:_ Создает или изменяет строку таблицы dealer_info + к user добавляет значения из этой таблицы, то есть можно вызвать $user->dealer_components_margin
- _Возвращает:_ Если успешно, то ->getDealerInfo(), иначе null

**->getComponentPrice($id = null);**
- _Описание:_ Возвращает значения таблицы components_dealer_price + к user добавляет объект ->ComponentsPrice
- _Возвращает:_ [['component_id'] => object ['user_id', 'component_id', 'price', 'value', 'type', 'android_id', 'change_time'], [...], ...]


**->setComponentsPrice($fields, $component_id, $id = null);**
- _Описание:_ Создает или изменяет строку таблицы components_dealer_price + к user добавляет объект ->ComponentsPrice
- _Возвращает:_ Если успешно, то ->ComponentsPrice, иначе null
- _Например:_ JFactory::getUser()->setComponentsPrice(["price" = 50, "value" => 100, "type" => 1], 1);

**->getCanvasesPrice($id = null);**

**->setCanvasesPrice($fields, $canvas_id, $id = null);**
- _Описание:_ Тоже самое, но с таблицей canvases_dealer_price

**->getFunctionComponentsPrice($function = null, $id = null);**
- _Описание:_ Возвращает стоимость компонентов или компонента
- _Возвращает:_ [0 => object ['price', 'component_id'], [...], ...] или (object) ['price']
- _Например:_ 
  - $user = JFactory::getUser();
  - $Components = $user->getFunctionComponentsPrice(); - Возвращает цену каждого компонента
  - $Component = $user->getFunctionComponentsPrice("MIN"); - Возвращает наименьшую стоимость среди всех компонентов

**->getFunctionCanvasesPrice($function = null, $id = null);**
- _Описание:_ Тоже самое, но с таблицей canvases_dealer_price

# Примечание
**$fields**
- _Описание:_ Значения как в базе данных, в виде массива или объекта.
- _Например для цены компонентов:_ JFactory::getUser()->setComponentsPrice(["value" => 100, "type" => 1], 1);