## Bitmap
```kotlin
public final class Bitmap implements Parcelable
```

- 안드로이드에서 이미지를 표현하기 위해 사용되는 객체로 이미지 파일을 디코딩하여 얻은, 픽셀 단위로 구성된 이미지 버퍼
- 각 비트는 하나의 픽셀의 색상이나 밝기에 대응한다.
<p align="left">
  <img src="https://github.com/user-attachments/assets/a474b868-d3db-4e3c-8afc-35a967d0ba9e" width="860" />
</p>

## 비트맵 동작원리
- 비트맵에서 이미지 데이터는 픽셀 격자로 저장되며, 각 픽셀의 색상은 그에 해당하는 비트 표현으로 결졍된다.
- 예를들어 24비트맵은 빨강, 초록, 파랑 각각에 8비트씩 할당하여 총 1600만 개 이상의 색상 조합을 표현 가능
- 이 픽셀들의 구체적인 배치와 색상 조합이 이미지의 시각적 구조를 정의하며, 이 때문에 비트맵은 디테일하고 복잡한 이미지에 적합하다.
- 하지만 이러한 디테일은 큰 파일 크기라는 비용을 동반한다.(메모리 문제)
- 특히 고해상도 이미지의 경우 저장 공간과 성능에 영향을 줄 수 있으므로 적절한 관리가 필요하다.

## 비트맵 생성하기
### 픽셀 배열로부터 생성
- 색상 값 배열과 크기를 이용하여 `Bitmap.createBitmap()` 을 사용해 비트맵을 생성할 수 있다.
- 이 방식은 원시 픽셀 데이터를 가지고 있을 때 이를 비트맵으로 만들고 싶을 때 유용하다
```kotlin
val width = 100
val height = 100
val pixels = IntArray(width * height) { Color.RED }
val bitmap = Bitmap.createBitmap(pixels, width, height, Bitmap.Config.ARGB_8888)
```

### 리소스로부터 생성하기
- BitmapFactory.decodeResource() 를 사용하여 앱에 포함된 리소스 이미지 파일을 디코딩할 수 있다. 
```kotlin
val bitmap = BitmapFactory.decodeResource(resources., R.drawable.image)
```

### 파일로부터 생성하기
- `BitmapFactory.decodeFile()` 을 사용하여 디바이스 파일 시스템에 저장된 이미지 파일을 디코딩할 수 있다.
```kotlin
val filePath = "/path/to/iamge.jpg"
val bitmap = BitmapFactory.decodeFile(filePath)
```

### 스트림으로부터 생성하기
- `BitmapFactory.decodeStream()` 을 사용해 입력 스트림(InputStream)에서 이미지를 디코딩할 수 있다.
- 네트워크 응답이나 기타 입력 스트림으로부터 이미지를 불러올 때 유용
```kotlin
val inputStream: InputStream = 
val bitmap = BitmapFactory.decodeStream(inputStream)
```

### 기존 Bitmap의 일부 영역으로부터 생성하기
- `Bitmap.createBitmap()` 을 사용하여 기존 비트맵의 특정 영역만 잘라 새 비트맵을 만들 수 있다.
- 이미지를 크롭할 때 유용
```kotlin
val originlaBitmap: Bitmap
val x = 50
val y = 50
val width = 100
val height = 100
val croppedBitmap = Bitmap.createBitmap(originalBitmap, x, y, width, height)
```

### 기존 Bitmap을 스케일링하여 생성하기
- `Bitmap.createScaledBitmap` 을 사용하여 기존 비트맵의 크기를 조정한 새로운 비트맵을 만들 수 있다.
- 썸네일 생성이나 특정 크기에 맞게 이미지를 조정할 때 유용
```kotlin
val originalBitmap: Bitmap
val newWidth = 200
val newHeight = 200
val scaledBitmap = Bitmap.createScaledBitmap(originalBitmap, newWidth, newHeight, true)
```

## 고려사항
- Android에서 비트맵을 다룰 때는 성능과 사용자 경험을 최적화하기 위해 메모리 관리, 스레드 관리가 필요하다
- 고해상도 이미지를  다운샘플이나 스케일링 없이 그대로 로드하면 사용 가능한 메모리를 빠르게 소진
- 사용하지 않는 비트맵은 `bitmap.recycle()`로 해제해야 한다.
- UI 스레드에서 실행 시 ANR 을 발생시킬 수 있다.(대용량 이미지일 경우)
- 여러 개의 비트맵을 다루는 경우 캐싱을 사용해 성능을 향상시킬 수 있다.

## 메모리 관리
- Bitmap은 항상 Java 객체지만, 픽셀은 버전에 따라 다른 힙에 저장된다.
<p align="left">
  <img src="https://github.com/user-attachments/assets/d20cf580-3fea-4588-b9b0-f75f5085c044" width="860" />
</p>

### recycle()
- Bitmap이 더 이상 쓰이지 않으면 `recycle()`을 통해 비트맵 메모리를 회수할 수 있습니다.
- 해당 비트맵을 더 이상 사용하지 않을 때만 recycle() 사용!. recycle()후 비트맵 그릴려고 시도하면 죽음
- 공식 샘플은 아래를 판별하고 둘 다 0이면 recycle()을 진행한다.
  - displayRefCount = Bitmap이 화면에 표시중인지
  - cacheRefCount = 메모리 캐시 보관중
```kotlin
private var cacheRefCount: Int = 0
private var displayRefCount: Int = 0

fun setIsDisplayed(isDisplayed: Boolean) {
    synchronized(this) {
        if (isDisplayed) {
            displayRefCount++
            hasBeenDisplayed = true
        } else {
            displayRefCount--
        }
    }
    checkState()
}

fun setIsCached(isCached: Boolean) {
    synchronized(this) {
        if (isCached) {
            cacheRefCount++
        } else {
            cacheRefCount--
        }
    }
    checkState()
}

@Synchronized
private fun checkState() {
    if (cacheRefCount <= 0
            && displayRefCount <= 0
            && hasBeenDisplayed
            && hasValidBitmap()
    ) {
        getBitmap()?.recycle()
    }
}

@Synchronized
private fun hasValidBitmap(): Boolean =
        getBitmap()?.run {
            !isRecycled
        } ?: false
```

## BitmapFactory.Options
- Bitmap Factory는 압축된 이미지 → Bitmap으로 변환하는 디코더 파이프라인
- 이중에서도 BitmapFactory.Options는 이미지를 어떤 해상도, 어떤 색공간, 어떤 메모리, 어던 방식으로 만들지를 정의할 수 있습니다.

### inJustDecodeBounds - 메타데이터만 읽기
```kotlin
public boolean inJustDecodeBounds;
```
- ture로 전달할 시 이미지 헤더만 읽고 픽셀 디코딩은 진행하지 않습니다.
- 메타데이터로 `outWidth`, `outHeight`, `outMimeType`만 가져옴
- 이미지를 로드하기전에 실제 크기 파악
- 적절한 inSampleSize 계산 후 실제 디코딩할 때 사용

### inSampleSize - 다운샘플링
```kotlin
public int inSampleSize;
```
- 예를들어 원본이 4000 * 3000일 때 `inSampleSize`가 4라고 가정하고 디코딩해보자.
- 그럼 1000 * 750으로 디코딩 된다.
- 즉, 픽섹을 줄인 채로 디코딩한다.

### inDensity / inTargetDensity / inScaled
- 이 셋은 하나의 수식이다.
```kotlin
최종 픽셀 크기 =
    rawDecodedSize
    × inTargetDensity
    / inDensity
    
이미지: 1000px, density=160 (mdpi)
화면: 320dpi (xhdpi)

→ 1000 × 320 / 160 = 2000px
```
- inScaled가 true일 시 BitmapFactory가 디코딩 단계에서 이 크기로 리사이즈한다.

### inBitmap
```kotlin
public Bitmap inBitmap;
```
- 새로운 Bitmap을 만들지 않고 기존 Bitmap의 픽셀 메모리에 덮어쓴다.
- 이 옵션을 설정하면 Options 객체를 취하는 디코딩 메서드가 콘텐처를 로드할 때 기존 비트맵을 재사용하려고 시도합니다.
- 즉, 비트맵의 메모리를 재사용하여 성능 향상 및 메모리 할당과 할당 해제가 모두 삭제됩니다.


## 다운샘플링 예시

### **1. 왜 이미지 다운샘플링이 필요한가?**
```
다운샘플링(downsampling) = 디코딩 단계에서 해상도를 줄여서 로드하는 것
```

- 만약 원본 이미지가 4000x3000을 가질 때 그대로 로드하면 OOM 발생가능성이 생깁니다.
메모리: 4000 × 3000 × 4bytes = 48MB
- 화면에 보여줘야할 픽셀은 1080x608 라고 가정할 때
  - → 메모리: 1080 × 608 × 4bytes = 2.6MB 이지만
  - 원본 이미지를 불러오면 45MB 이미지를 메모리에 올린 뒤 실제로는 2.5MB 분량만 화면에 사용하게 됩니다.
  - (불필요한 메모리 잡아먹음)
- 그래서 처음부터 필요한 화면의 해상도로 디코딩하는 과정이 필요합니다.
  - 보여줘야할 화면의 해상도를 구하고 원본 이미지가 화면의 해상도보다 크다면 다운샘플링 과정이 필요합니다.
- 그래서 `BitmapFactory의 Option`의 두 속성을 사용합니다.
  - `inJustDecodeBounds`: 메타데이터만 읽음(크기 먼저 읽음, 이과정에서 디코딩 안함)
  - `inSampleSize`: 다운샘플링 배수, 원본이 4000 x 3000일 때 SampleSize가 4라면 1000 x 750으로 디코딩 됨

### 2. 예시 코드
```kotlin
private fun downSample(
   context: Context,
   uri: Uri,
   maxWidth: Int,
   maxHeight: Int
): Bitmap? {
   val options = BitmapFactory.Options().apply {
      inJustDecodeBounds = true // 해당 속성 true로 메타데이터만 로드함
   }
   context.contentResolver.openInputStream(uri).use {
       BitmapFactory.decodeStream(it, null, options)
   } // 디코딩 X, 메타데이터만 가지고 있음

    options.inSampleSize = calculateInSampleSize(options, maxWidth, maxHeight)
    options.inJustDecodeBounds = false
    // inSampleSize 배수를 구해왔으니 false로 이제 디코딩 해올거임

    return context.contentResolver.openInputStream(uri).use {
         itmapFactory.decodeStream(it, null ,options)
       }
}
    
private fun calculateInSampleSize(
   options: BitmapFactory.Options,
   maxWidth: Int,
   maxHeight: Int
): Int {
    val (width, height) = options.outWidth to options.outHeight
    var inSampleSize = 1 // 초기값 = 1

    // 원본 이미지 값이 로드해야할 이미지 값보다 클 때 
    if (height > maxHeight || width > maxWidth) {
        val halfHeight = height / 2
        val halfWidth = width / 2
        while ((halfHeight / inSampleSize) >= maxHeight && (halfWidth / inSampleSize) >= maxWidth) {
           inSampleSize *= 2 // 2배수로 증가함
           }
        }

        return inSampleSize
}
```