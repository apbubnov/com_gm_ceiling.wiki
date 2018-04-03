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

**function 