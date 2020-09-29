Создание нового раздела (Без доменов)

### Создаем модель и миграцию:

`php artisan make:model Models/{Model} -m`

Укажем редактируемые атрибуты:

```
/**
 * The attributes that are mass assignable.
 *
 * @var array
 */
protected $fillable = [
    'field1',
    'field2'
];
```

### Создадим ресурс:

`php artisan make:resource {Model}Resource`

### Создадим store/update реквест:

`php artisan make:request Store{Model}`

В методе `authorize` вернем `true`, если нет требований по авторизации:

```
/**
 * Determine if the user is authorized to make this request.
 *
 * @return bool
 */
public function authorize()
{
    return true;
}
```

Укажем правила валидации для `fillable` полей:

```
/**
 * Get the validation rules that apply to the request.
 *
 * @return array
 */
public function rules()
{
    return [
	'field1' => 'required|min:3|max:100',
	'field2' => 'required|min:3|max:100'
    ];
}
```

### Создадим репозиторий:

`php artisan repository:generate Models/{Model}`

### Создадим api контроллер:

`php artisan make:controller API/{Model}Controller --api --model=Models/{Model}`

```
<?php

namespace App\Http\Controllers\API;

use App\Http\Controllers\Controller;
use App\Http\Requests\StoreOption;
use App\Http\Resources\OptionResource;
use App\Models\Option;
use App\Repositories\Options\OptionsRepository;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Http\Resources\Json\AnonymousResourceCollection;

class OptionController extends Controller
{
    /**
     * Display a listing of the resource.
     *
     * @param Request $request
     * @param OptionsRepository $options
     * @return AnonymousResourceCollection
     */
    public function index(Request $request, OptionsRepository $options)
    {
        return OptionResource::collection(
            $options->scope($request)
                ->latest()
                ->smartPaginate()
        );
    }

    /**
     * Store a newly created resource in storage.
     *
     * @param StoreOption $request
     * @return OptionResource
     */
    public function store(StoreOption $request)
    {
        return new OptionResource(
            Option::create($request->all())
        );
    }

    /**
     * Display the specified resource.
     *
     * @param Option $option
     * @return OptionResource
     */
    public function show(Option $option)
    {
        return new OptionResource(
            $option
        );
    }

    /**
     * Update the specified resource in storage.
     *
     * @param StoreOption $request
     * @param Option $option
     * @return OptionResource
     */
    public function update(StoreOption $request, Option $option)
    {
        return new OptionResource(
            $option->update($request->all())
        );
    }

    /**
     * Remove the specified resource from storage.
     *
     * @param Option $option
     * @return JsonResponse
     */
    public function destroy(Option $option)
    {
        $option->delete();
        return response()->json(null, 204);
    }
}
```

### Добавим роут `api`:

```
Route::middleware(['auth'])->namespace('API')->group(function () {;
    Route::apiResource('{model}', {Model}Controller::class)->only(['index', 'store', 'show', 'update']);
});
```