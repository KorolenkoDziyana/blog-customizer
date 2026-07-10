# Подробное объяснение реализации кастомизации статьи

Этот документ описывает, как устроена логика формы настройки статьи. Изменения находятся в:

- `src/components/app/app.tsx`;
- `src/components/article-params-form/ArticleParamsForm.tsx`;
- `src/components/article-params-form/ArticleParamsForm.module.scss`;
- `src/ui/select/Select.tsx`.

## 1. Какие данные есть в проекте

В `src/constants/articleProps.ts` описаны все допустимые варианты настроек:

- `fontFamilyOptions` — семейства шрифтов;
- `fontSizeOptions` — размеры шрифта;
- `fontColors` — цвета текста;
- `backgroundColors` — цвета фона;
- `contentWidthArr` — ширина контента.

Все варианты имеют один тип `OptionType`:

```ts
type OptionType = {
	title: string;
	value: string;
	className: string;
	optionClassName?: string;
};
```

`title` нужен для подписи в интерфейсе, `value` передаётся в CSS-переменную, а `className` и `optionClassName` нужны готовым UI-компонентам для визуального оформления выбранного значения.

`defaultArticleState` хранит начальные настройки страницы. Он используется в двух местах: как первое состояние при открытии страницы и как значение для сброса.

```ts
export const defaultArticleState = {
	fontFamilyOption: fontFamilyOptions[0],
	fontColor: fontColors[0],
	backgroundColor: backgroundColors[0],
	contentWidth: contentWidthArr[0],
	fontSizeOption: fontSizeOptions[0],
};
```

Из этого объекта выводится тип `ArticleStateType`. Благодаря этому TypeScript знает точную структуру объекта с параметрами и не позволяет случайно передать в приложение неполные данные.

## 2. Почему используются два состояния

В задаче есть важное требование: изменение поля формы не должно сразу менять статью. Поэтому одного состояния недостаточно.

| Состояние      | Где хранится        | Для чего нужно                                                                                        |
| -------------- | ------------------- | ----------------------------------------------------------------------------------------------------- |
| `articleState` | `App`               | Уже применённые параметры статьи. Их значения попадают в CSS-переменные.                              |
| `formState`    | `ArticleParamsForm` | Черновые значения формы. Они меняются при выборе вариантов, но не влияют на статью до отправки формы. |

Такая схема выглядит так:

```text
Select / RadioGroup
        ↓
    formState
        ↓ «Применить»
      onApply
        ↓
   articleState в App
        ↓
 CSS-переменные
        ↓
      Article
```

## 3. Компонент App: применённые параметры

В `app.tsx` подключён хук `useState`:

```ts
const [articleState, setArticleState] = useState(defaultArticleState);
```

Разбор этой строки:

1. `articleState` — текущее применённое состояние статьи.
2. `setArticleState` — функция React для замены этого состояния.
3. `defaultArticleState` — начальное значение до любых действий пользователя.

Ранее CSS-переменные всегда брались непосредственно из `defaultArticleState`. Теперь они используют `articleState`:

```tsx
style={
  {
    '--font-family': articleState.fontFamilyOption.value,
    '--font-size': articleState.fontSizeOption.value,
    '--font-color': articleState.fontColor.value,
    '--container-width': articleState.contentWidth.value,
    '--bg-color': articleState.backgroundColor.value,
  } as CSSProperties
}
```

Почему это работает:

1. React добавляет эти inline-стили к элементу `<main>`.
2. CSS-переменные наследуются дочерними компонентами.
3. Стили `Article` и `Text` уже используют переменные, например `var(--font-color)` и `var(--container-width)`.
4. После вызова `setArticleState` React повторно рендерит `App` с новыми значениями переменных.
5. CSS автоматически меняет внешний вид статьи; вручную изменять стили каждого текстового элемента не требуется.

`as CSSProperties` сообщает TypeScript, что объект содержит CSS-свойства. Стандартный тип React не перечисляет пользовательские CSS-переменные вроде `--font-size`, поэтому без этого приведения возникла бы ошибка типизации.

Форма получает функцию установки состояния через пропс:

```tsx
<ArticleParamsForm onApply={setArticleState} />
```

`App` не передаёт форме свой внутренний setter напрямую по имени и не знает деталей полей формы. Он только говорит: «когда форма применит полный объект настроек, используй его как новое состояние статьи».

## 4. Тип пропсов формы

В `ArticleParamsForm.tsx` определён контракт компонента:

```ts
type ArticleParamsFormProps = {
	onApply: (articleState: ArticleStateType) => void;
};
```

Это означает, что `ArticleParamsForm` обязана получить функцию `onApply`, принимающую полный объект `ArticleStateType` и ничего не возвращающую. Тип защищает от передачи обработчика с неправильными данными.

Компонент получает пропс деструктуризацией:

```ts
export const ArticleParamsForm = ({ onApply }: ArticleParamsFormProps) => {
```

Так внутри формы можно вызвать `onApply(formState)`, не зная, каким именно образом родитель сохранит результат.

## 5. Локальное состояние формы и панели

В компоненте формы определены три значения:

```ts
const [isOpen, setIsOpen] = useState(false);
const [formState, setFormState] = useState(defaultArticleState);
const containerRef = useRef<HTMLDivElement>(null);
```

### `isOpen`

Хранит, открыта ли боковая панель. Начальное значение `false`, поэтому при первой загрузке страница не перекрыта формой.

### `formState`

Хранит черновые значения контролов. Оно начинается с `defaultArticleState`, но меняется только внутри формы. Пока пользователь не нажмёт «Применить», это состояние не передаётся в `App`.

### `containerRef`

Это ссылка на DOM-элемент, в который входят и кнопка-стрелка, и `<aside>` с панелью. Ссылка нужна, чтобы при клике определить: пользователь нажал внутри интерфейса формы или снаружи него.

## 6. Открытие и закрытие панели

Стрелка получает текущее состояние и обработчик:

```tsx
<ArrowButton isOpen={isOpen} onClick={() => setIsOpen((open) => !open)} />
```

Функциональная форма `setIsOpen((open) => !open)` важна: React передаёт в `open` гарантированно актуальное предыдущее значение. Если панель закрыта, получится `true`; если открыта — `false`.

Класс открытого состояния добавляется через `clsx`:

```tsx
<aside className={clsx(styles.container, { [styles.container_open]: isOpen })}>
```

Когда `isOpen === true`, результатом будет два класса: базовый `container` и `container_open`. В CSS второй класс меняет `transform`, и панель плавно выезжает на экран. При `false` добавляется только `container`, поэтому панель остаётся за его пределами.

### Закрытие кликом вне панели

Для закрытия за пределами панели используется `useEffect`:

```ts
useEffect(() => {
	const closeOnOutsideClick = (event: MouseEvent) => {
		if (
			event.target instanceof Node &&
			!containerRef.current?.contains(event.target)
		) {
			setIsOpen(false);
		}
	};

	if (isOpen) window.addEventListener('mousedown', closeOnOutsideClick);
	return () => window.removeEventListener('mousedown', closeOnOutsideClick);
}, [isOpen]);
```

Порядок работы:

1. `useEffect` выполняется после рендера и каждый раз, когда меняется `isOpen`.
2. Если панель закрыта, обработчик на `window` не добавляется.
3. Если панель открыта, создаётся обработчик `mousedown` для всего окна браузера.
4. `containerRef.current?.contains(event.target)` возвращает `true`, если целью клика была стрелка, сама панель или любой вложенный элемент — например, пункт выпадающего списка.
5. Если цель клика не находится внутри контейнера, вызывается `setIsOpen(false)`.
6. Возвращаемая функция всегда удаляет обработчик. Это предотвращает накопление слушателей и утечки памяти при повторных открытиях, закрытии или размонтировании компонента.

## 7. Универсальное изменение поля

У всех пяти параметров форма данных одинакова: нужно заменить одну опцию в объекте `formState`. Поэтому используется единая функция:

```ts
const updateField = (field: keyof ArticleStateType, value: OptionType) => {
	setFormState((state) => ({ ...state, [field]: value }));
};
```

Разбор:

1. `field: keyof ArticleStateType` разрешает передать только ключ, который реально есть в состоянии: например, `fontColor` или `contentWidth`.
2. `value: OptionType` гарантирует единый формат всех вариантов.
3. Внутри setter используется функция с предыдущим `state`, поэтому обновление корректно даже при нескольких быстрых действиях пользователя.
4. `{ ...state }` создаёт новый объект вместо изменения старого. Это обязательный принцип React: состояние нельзя мутировать напрямую.
5. `[field]: value` заменяет только выбранное поле, а остальные настройки сохраняет.

Пример для шрифта:

```tsx
<Select
	title='Шрифт'
	selected={formState.fontFamilyOption}
	options={fontFamilyOptions}
	onChange={(option) => updateField('fontFamilyOption', option)}
/>
```

`Select` отображает `selected`, показывает варианты `options`, а при выборе вызывает `onChange`. Лямбда получает выбранный объект и передаёт его в универсальную функцию вместе с именем поля.

По тому же принципу подключены:

- `RadioGroup` для `fontSizeOption`;
- `Select` для `fontColor`;
- `Select` для `backgroundColor`;
- `Select` для `contentWidth`.

## 8. Отправка формы: кнопка «Применить»

Форма получает обработчик:

```tsx
<form className={styles.form} onSubmit={handleSubmit} onReset={handleReset}>
```

А кнопка «Применить» имеет HTML-тип `submit`:

```tsx
<Button title='Применить' htmlType='submit' type='apply' />
```

Поэтому по клику браузер вызывает `handleSubmit`:

```ts
const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
	event.preventDefault();
	onApply(formState);
};
```

`event.preventDefault()` отменяет стандартное поведение HTML-формы — отправку данных и перезагрузку страницы. После этого `onApply(formState)` передаёт весь черновик в `App`. Там `setArticleState` сохраняет его как применённое состояние, а CSS-переменные меняют статью.

Важно: обработчик не меняет `formState`. Значения в форме остаются теми, которые пользователь только что применил.

## 9. Сброс параметров

Кнопка «Сбросить» имеет тип `reset`:

```tsx
<Button title='Сбросить' htmlType='reset' type='clear' />
```

Это вызывает событие `reset` у `<form>`, и React запускает `handleReset`:

```ts
const handleReset = () => {
	setFormState(defaultArticleState);
	onApply(defaultArticleState);
};
```

Обе строки необходимы:

1. `setFormState(defaultArticleState)` визуально возвращает контролы формы к исходным значениям.
2. `onApply(defaultArticleState)` сразу обновляет применённое состояние в `App`, а значит и внешний вид статьи.

Если оставить только первую строку, форма выглядела бы сброшенной, но статья продолжала бы отображаться со старыми применёнными стилями. Если оставить только вторую, статья сбросилась бы, а форма показывала бы устаревшие значения. Требование задачи выполняется только при выполнении обеих операций.

## 10. Разметка формы и стили

В форме есть заголовок, блок полей и нижняя область кнопок:

```tsx
<Text as='h2' size={31} weight={800} uppercase>
  Задайте параметры
</Text>
<div className={styles.fields}>...</div>
<div className={styles.bottomContainer}>...</div>
```

В `ArticleParamsForm.module.scss` добавлен класс `.fields`:

```scss
.fields {
	display: flex;
	flex-direction: column;
	gap: 50px;
	margin-top: 50px;
}
```

Он располагает контролы вертикально, создаёт между ними одинаковый интервал и отделяет поля от заголовка. Контейнер формы уже использует `flex-direction: column`, а у блока кнопок есть `margin-top: auto`; поэтому кнопки удерживаются у нижней части боковой панели независимо от количества свободного пространства.

## 11. Исправление в Select

В `src/ui/select/Select.tsx` была строка:

```tsx
data-status={status}
```

Переменная `status` нигде не объявлялась. TypeScript сообщил бы об ошибке `Cannot find name 'status'`, а приложение не собралась бы. Строка удалена, потому что компонент не передаёт и не использует состояние валидации. Остальной атрибут `data-selected` сохранён: он используется стилями для оформления выбранного элемента.

## 12. Что не изменялось

- Компонент `Article` не менялся: он уже получает стили через наследуемые CSS-переменные.
- UI-компоненты `Button`, `RadioGroup`, `ArrowButton` не менялись: форма использует их публичные пропсы.
- Константы с вариантами не менялись: форма берёт из них данные и начальное состояние.

## 13. Как проверить работу вручную

После установки зависимостей выполните в папке проекта:

```bash
npm install
npm run storybook
```

Для проверки приложения используйте:

```bash
npm run build
npm run start
```

Проверочный сценарий:

1. Откройте страницу: панель должна быть закрыта, статья должна иметь начальные стили.
2. Нажмите стрелку: панель должна выехать.
3. Нажмите стрелку повторно: панель должна скрыться.
4. Откройте панель и кликните по статье: панель должна закрыться.
5. Откройте панель, выберите иной шрифт, цвет, фон, размер или ширину: статья не должна измениться до отправки формы.
6. Нажмите «Применить»: статья должна получить все новые параметры одновременно.
7. Измените несколько полей и нажмите «Сбросить»: и форма, и статья должны вернуться к значениям, которые были при первом открытии страницы.

## 14. Запуск локального сервера

Для запуска приложения используется команда из `package.json`:

```bash
npm run start
```

Она запускает Webpack в режиме разработки. Перед запуском необходимо установить зависимости:

```bash
npm install
```

### Что происходит при запуске

1. `npm` читает скрипт `start` из `package.json`.
2. Скрипт вызывает `webpack serve` с конфигурацией из `webpack/webpack.config.js`.
3. Конфигурация разработки подключает файл `webpack/webpack.dev.js`.
4. В `webpack.dev.js` задан `webpack-dev-server`.
5. У сервера настроен порт `8080`, поэтому приложение доступно по адресу:

```text
http://localhost:8080
```

6. Параметр `hot: true` включает горячую перезагрузку: после сохранения изменений Webpack обновляет страницу или изменённый модуль без ручного перезапуска сервера.
7. После запуска можно проверить доступность сервера, открыв адрес в браузере или убедившись, что порт `8080` принимает подключения.

Для остановки сервера нужно перейти в терминал, в котором он запущен, и нажать `Ctrl + C`.
