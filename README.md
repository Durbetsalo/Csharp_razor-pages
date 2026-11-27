# Student Razor Pages

Учебный проект на ASP.NET Core Razor Pages. Приложение показывает работу со студентами, группами и направлениями подготовки: создание, просмотр, редактирование, поиск и удаление записей.

## Запуск проекта

Для работы нужен .NET SDK 10.

1. Откройте корневую папку проекта в терминале.
2. Выполните:

```powershell
dotnet run --project .\StudentRazorPages\StudentRazorPages.csproj
```

3. В терминале найдите строку `Now listening on:` и откройте указанный адрес в браузере.
4. Откройте списки:

```text
/Students/Index
/Groups/Index
```

Для остановки приложения нажмите `Ctrl+C`.

Сборка проекта выполняется командой:

```powershell
dotnet build .\StudentRazorPages\StudentRazorPages.csproj
```

## Структура проекта

```text
StudentRazorPages/       Основное Razor Pages-приложение
  Pages/                 Страницы сайта
    Students/            Страницы студентов
    Groups/              Страницы групп
    Shared/              Общие шаблоны и JS для валидации
  Program.cs             Точка запуска приложения

StudentApi.Data/         DTO и сервисы для работы с данными
  DTOs/                  Классы входных и выходных данных
  Services/              Интерфейсы и реализации сервисов

StudentApiWithDB/        Пример API с базой данных
StudentMvc/              Пример MVC-приложения
```

Запускаемый проект находится в папке `StudentRazorPages`.

## Как устроено ASP.NET Core-приложение

Файл `StudentRazorPages/Program.cs` является точкой запуска приложения.

В нем регистрируются сервисы через внедрение зависимостей:

```csharp
builder.Services.AddRazorPages();
builder.Services.AddScoped<IStudentService, StudentService>();
builder.Services.AddScoped<IGroupService, GroupService>();
builder.Services.AddScoped<IStudyProgramService, StudyProgramService>();
```

Эта запись означает: когда Razor Page запрашивает `IStudentService`, ASP.NET Core самостоятельно создаст объект `StudentService`.

Внедрение зависимости упрощает замену реализаций и уменьшает количество ручного создания объектов.

Запуск обработки Razor Pages выполняет строка:

```csharp
app.MapRazorPages();
```

Она сообщает приложению искать страницы в папке `Pages`.

## Что такое Razor Page

Razor Page состоит из двух связанных файлов:

1. `.cshtml` — HTML-разметка и Razor-код;
2. `.cshtml.cs` — C#-логика страницы.

Например:

```text
Pages/Students/Create.cshtml
Pages/Students/Create.cshtml.cs
```

`Create.cshtml` отвечает за отображение формы. `Create.cshtml.cs` принимает данные из формы, проверяет их и сохраняет с помощью сервиса.

Каждая Razor Page наследуется от `PageModel`:

```csharp
public class Create : PageModel
```

`PageModel` позволяет странице загружать данные, проверять `ModelState`, возвращать HTML или перенаправлять пользователя.

## Адреса страниц

Начало Razor-файла выглядит следующим образом:

```html
@page
@model StudentRazorPages.Pages.Students.Create
```

`@page` означает, что файл является веб-страницей.

`@model` показывает, какой класс содержит данные и логику страницы.

Файл:

```text
Pages/Students/Create.cshtml
```

доступен по адресу:

```text
/Students/Create
```

Файл:

```text
Pages/Groups/Index.cshtml
```

доступен по адресу:

```text
/Groups/Index
```

## Связь HTML-формы и C#

Для передачи объекта формы используется:

```csharp
[BindProperty]
public StudentCreateDto Input { get; set; } = new();
```

`[BindProperty]` позволяет ASP.NET Core автоматически заполнить свойства объекта данными HTML-формы.

Например:

```html
<input asp-for="Input.Name" />
<input asp-for="Input.Age" />
```

При отправке формы браузером ASP.NET Core заполняет примерно такие значения:

```csharp
Input.Name = "Иван";
Input.Age = 20;
```

Класс данных находится в `StudentApi.Data/DTOs/Student/StudentCreateDto.cs`.

DTO — сокращение от Data Transfer Object. Он описывает данные, передаваемые между веб-страницей и приложением.

Пример DTO:

```csharp
public class StudentCreateDto
{
    [Required(ErrorMessage = "Имя студента обязательно")]
    [StringLength(50, MinimumLength = 1,
        ErrorMessage = "Для имени от 1 до 50 символов")]
    public string Name { get; set; } = string.Empty;

    [Range(1, 150,
        ErrorMessage = "Задайте возраст в диапазоне от 1 до 150")]
    public int Age { get; set; }

    public int? GroupId { get; set; }
}
```

## Валидация данных

Валидация задается атрибутами `System.ComponentModel.DataAnnotations`.

Основные атрибуты:

| Атрибут | Назначение |
|---|---|
| `[Required]` | Поле обязательно для заполнения |
| `[StringLength]` | Ограничивает минимальную и максимальную длину текста |
| `[Range]` | Ограничивает числовой диапазон |
| `[EmailAddress]` | Проверяет формат электронной почты |

Проверка выполняется на сервере и в браузере.

На сервере используется `ModelState`:

```csharp
if (!ModelState.IsValid)
{
    await LoadGroupsAsync();
    return Page();
}
```

Если данные неверны:

- одна и та же форма остается открытой;
- пользователь видит ошибки;
- список выпадающего меню загружается повторно;
- сохранение не выполняется.

Если данные верны:

```csharp
await _studentService.CreateAsync(Input);
return RedirectToPage("./Index");
```

запись сохраняется и приложение переходит к списку.

В `.cshtml` ошибки конкретного поля выводятся так:

```html
<span asp-validation-for="Input.Name" class="text-danger"></span>
```

Общие ошибки формы выводятся так:

```html
<div asp-validation-summary="ModelOnly" class="text-danger mb-3"></div>
```

Клиентская валидация подключается на странице:

```html
@section Scripts
{
    <partial name="Shared/_ValidationScriptsPartial" />
}
```

Сначала данные проверяются в браузере, затем обязательно проверяются сервером.

## Выпадающий список связанных данных

При создании или редактировании студента вместо ввода числового `GroupId` используется выпадающий список.

На сервере создается список `SelectListItem`:

```csharp
private async Task LoadGroupsAsync()
{
    var groups = await _groupService.GetAllAsync(null);

    GroupList = groups.Select(x =>
        new SelectListItem(x.Name, x.Id.ToString()));
}
```

Первый параметр задает название для пользователя, а второй — идентификатор, который отправляется в DTO:

```text
Отображается: Группа ИТ-101
Отправляется: 5
```

В Razor Page список подключается так:

```html
<select asp-for="Input.GroupId" asp-items="Model.GroupList">
    <option value="">-- Выберите группу --</option>
</select>
```

Аналогично для направлений подготовки используются `StudyProgramList` в страницах групп.

## Открытие страницы создания

При переходе на `/Students/Create` браузер отправляет GET-запрос.

ASP.NET Core вызывает метод:

```csharp
public async Task<IActionResult> OnGet()
{
    await LoadGroupsAsync();
    return Page();
}
```

Метод выполняет такие действия:

1. Загружает список групп.
2. Записывает список в `GroupList`.
3. Возвращает HTML-файл `Create.cshtml`.

## Отправка формы создания

Когда пользователь нажимает кнопку создания, браузер отправляет POST-запрос.

ASP.NET Core вызывает метод:

```csharp
public async Task<IActionResult> OnPostAsync()
```

Дальнейшая логика выглядит следующим образом:

```csharp
if (!ModelState.IsValid)
{
    await LoadGroupsAsync();
    return Page();
}

await _studentService.CreateAsync(Input);
return RedirectToPage("./Index");
```

Если валидация прошла, вызывается сервис сохранения. Затем пользователь перенаправляется в список студентов.

## Редактирование записи

Адрес редактирования содержит идентификатор:

```html
@page "{id:int}"
```

Например:

```text
/Students/Update/5
```

Здесь `5` передается в параметр `id`:

```csharp
public async Task<IActionResult> OnGetAsync(int id)
{
    var student = await _studentService
        .GetByIdForUpdateAsync(id);

    if (student is null)
    {
        return NotFound();
    }

    await LoadGroupsAsync();
    Input = student;

    return Page();
}
```

Если запись существует:

1. она загружается из сервиса;
2. данные записываются в `Input`;
3. форма открывается уже заполненной;
4. загружается список связанных данных.

Если запись не найдена, приложение возвращает HTTP 404.

При сохранении вызывается:

```csharp
var updated = await _studentService.UpdateAsync(id, Input);
```

Если запись была удалена до сохранения:

```csharp
if (!updated)
{
    ModelState.AddModelError(
        string.Empty,
        "Не удалось обновить студента, возможно он был удален.");
}
```

Ошибка с ключом `string.Empty` относится ко всей форме, а не к отдельному полю.

## PRG-паттерн

Проект использует паттерн PRG:

```text
POST -> обработка -> Redirect -> GET
```

Процесс выглядит так:

1. Пользователь отправляет форму методом POST.
2. Данные сохраняются.
3. Сервер отвечает перенаправлением.
4. Браузер выполняет GET-запрос.
5. Пользователю показывается обновленный список.

Это позволяет избежать повторного сохранения записи при обновлении страницы браузером.

## Поиск

Поиск реализован свойством с атрибутами:

```csharp
[BindProperty(SupportsGet = true)]
[StringLength(200,
    ErrorMessage =
        "Поисковый запрос не должен превышать 200 символов")]
public string? SearchTerm { get; set; }
```

`SupportsGet = true` позволяет связывать свойство с параметрами строки запроса.

Например:

```text
/Students/Index?SearchTerm=Иван
```

После этого вызывается:

```csharp
Students = await _studentService.GetAllAsync(SearchTerm);
```

Сервис получает строку поиска и возвращает отфильтрованные записи.

В форме поиска используется обычный GET-запрос:

```html
<form method="get">
```

Если поисковый запрос длиннее 200 символов, список не загружается и пользователю показывается ошибка.

## Удаление записи

В `_StudentRow.cshtml` используется POST-форма:

```html
<form method="post"
      asp-page-handler="Delete"
      asp-route-id="@Model.Id">
```

Она вызывает метод в PageModel:

```csharp
public async Task<IActionResult> OnPostDeleteAsync(int id)
```

В методе вызывается удаление:

```csharp
var success = await _studentService.DeleteAsync(id);
```

Для передачи сообщения об ошибке используется `[TempData]`:

```csharp
[TempData]
public string? DeleteErrorMessage { get; set; }
```

`TempData` хранит сообщение до следующего HTTP-запроса. Это важно при удалении, потому что операция завершается перенаправлением через GET.

При успехе пользователь снова видит обновленный список.

При ошибке удаленный или уже отсутствующий объект не считается удаленным успешно, а пользователю показывается сообщение об ошибке.

## Страницы деталей

Страницы `Details` получают идентификатор из маршрута:

```html
@page "{id:int}"
```

Затем вызывается получение записи:

```csharp
var student = await _studentService.GetByIdAsync(id);

if (student is null)
{
    return NotFound();
}
```

Маршрут `{id:int}` обеспечивает целочисленный идентификатор. Если передан текст, сервер возвращает 404.

## Основные маршруты

```text
/Students/Index
/Students/Create
/Students/Details/{id}
/Students/Update/{id}

/Groups/Index
/Groups/Create
/Groups/Details/{id}
/Groups/Update/{id}
```

Примеры полного адреса:

```text
http://localhost:5000/Students/Index
http://localhost:5000/Groups/Create
http://localhost:5000/Students/Update/2
```

Порт может отличаться от `5000`. Он определяется при запуске и выводится в терминале.

## Как проверить приложение

### Создание студента

1. Откройте `/Students/Create`.
2. Оставьте имя пустым и нажмите создание.
3. Проверьте сообщение об обязательном имени.
4. Введите возраст вне диапазона от 1 до 150.
5. Проверьте сообщение о допустимом диапазоне.
6. Введите корректные данные и сохраните запись.
7. Проверьте появление студента в `/Students/Index`.

### Редактирование студента

1. Откройте `/Students/Details/{id}`.
2. Нажмите «Редактировать».
3. Проверьте пустое имя.
4. Проверьте возраст меньше 1 или больше 150.
5. Сохраните корректные изменения.

### Поиск

1. Откройте `/Students/Index`.
2. Введите существующее имя.
3. Проверьте отфильтрованный список.
4. Введите несуществующее имя.
5. Проверьте пустой результат.
6. Нажмите сброс фильтра.

### Работа с группами

1. Откройте `/Groups/Create`.
2. Проверьте обязательность названия.
3. Проверьте обязательность направления подготовки.
4. Создайте группу.
5. Проверьте просмотр, редактирование и удаление.

## Полный поток обработки

Обычная загрузка страницы:

```text
Пользователь открывает страницу
            ↓
Браузер отправляет HTTP-запрос
            ↓
ASP.NET Core выбирает Razor Page
            ↓
Вызывается OnGet или OnGetAsync
            ↓
PageModel вызывает сервис
            ↓
Сервис получает или изменяет данные
            ↓
PageModel передает данные в cshtml
            ↓
Razor генерирует HTML
            ↓
HTML отправляется в браузер
```

Отправка формы:

```text
Пользователь заполняет форму
            ↓
Браузер отправляет POST-запрос
            ↓
ASP.NET Core заполняет DTO
            ↓
Атрибуты проверяют значения
            ↓
Если данные неверны: возвращается Page()
            ↓
Если данные верны: вызывается сервис
            ↓
Данные сохраняются
            ↓
Происходит RedirectToPage
            ↓
Открывается обновленный список
```

## Важные понятия

- `.cshtml` — внешний вид и разметка страницы.
- `.cshtml.cs` — логика и обработчики запросов.
- `OnGetAsync` — обработка открытия страницы методом GET.
- `OnPostAsync` — обработка отправленной формы методом POST.
- `Input` — данные HTML-формы.
- DTO — описание данных формы.
- `ModelState` — результат серверной валидации.
- Сервис — класс для получения и изменения данных.
- `RedirectToPage` — перенаправление пользователя.
- `TempData` — сообщение, которое должно пережить редирект.
- `{id:int}` — целочисленный параметр маршрута.
- `asp-validation-for` — вывод ошибки конкретного поля.
- `asp-validation-summary` — вывод общих ошибок формы.
