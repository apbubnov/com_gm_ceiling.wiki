# object DealerPrice

**Данные**
- _user_id:_ id дилера
- _canvas_id:_ id полотна
- _price:_ цена при изменении
- _value:_ значение для изменения
- _type:_ тип изменения
- _android_id:_ id для андроида
- _change_time:_ дата последнего изменения

**Формулы изменений при определенном типе (type)**
- _**0:**_ изменения не учитываются и цена берется из другой таблицы : **newPrice = Price**
- _**1:**_ точное значение : **newPrice = price**
- _**2:**_ разница : **newPrice = Price + value**
- _**3:**_ процент от цены : **newPrice = Price + Price * (value / 100)**
- _**4:**_ разница : **newPrice = price + value**
- _**5:**_ процент от цены : **newPrice = price + price * (value / 100)**

**function dealer_margin($price, $margin, $objectDealerPrice)**

    $result = 0;
    $objectDealerPrice->value = floatval($objectDealerPrice->value);
    $objectDealerPrice->price = floatval($objectDealerPrice->price);
    switch ($objectDealerPrice->type)
    {
        case 0: $result = $price; break;
        case 1: $result = $objectDealerPrice->price; break;
        case 2: $result = $price + $objectDealerPrice->value; break;
        case 3: $result = $price + $price * $objectDealerPrice->value / 100; break;
        case 4: $result = $objectDealerPrice->price + $objectDealerPrice->value; break;
        case 5: $result = $objectDealerPrice->price + $objectDealerPrice->price * $objectDealerPrice->value / 100; break;
    }
    return margin($result, $margin);
