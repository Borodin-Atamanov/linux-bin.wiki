Можно сделать git репозитарий со скриптами
== Добавить автора в EXIF-данные ==
time exiftool -Artist='Borodin-Atamanov.ru' -Copyright='Borodin-Atamanov.ru©' -By-line='Borodin-Atamanov.ru' -Credit='Borodin-Atamanov.ru' -Contact='photos@Borodin-Atamanov.ru' '-xmp-xmprights:marked=1' -overwrite_original *.*

== Применить denoise-фильтры к изображениям ==
=== ffmpeg ===
==== Обработать все изображения как единый видео-поток ====
for filter in smartblur=luma_radius=1.1:luma_strength=1:luma_threshold=27,dctdnoiz=20:n=4,sab,sab,sab,sab,sab,sab,unsharp=luma_msize_x=3:luma_msize_y=3:luma_amount=1.1:chroma_amount=1 ; do DIR=$(echo ${filter} | sed 's/[^a-zA-Z0-9]//g'); mkdir -pv "$DIR"; ext=$(ls *.* -F | grep -v / -1 | head -n 1); ext="\*.${ext##*.}"; ext=${ext:1}; echo "${ext}"; time ffmpeg -hide_banner -r 30 -y -f image2 -pattern_type glob -i "$ext" -r 30 -vf "${filter}" -qscale:v 0 -f image2 "$DIR/%010d.png"; done;

==== Каждое изображение отдельно (медленнее, имеет смысл только когда у изображений разное разрешение) ====
<pre>
MAX_JOBS=1; \
NEWDIR="filtered-by-ffmpeg-images-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.*; do ( echo "   $f"; \
for filter in \
pp=ac/al/dr/ha/va,unsharp \ smartblur=luma_radius=1.1:luma_strength=1:luma_threshold=27,dctdnoiz=20:n=4,sab,sab,sab,sab,sab,sab,unsharp=luma_msize_x=3:luma_msize_y=3:luma_amount=1.1:chroma_amount=1 \
smartblur,normalize=blackpt=black:whitept=white:smoothing=0:independence=1,smartblur,unsharp \
; \
do \
DIR=$(echo ${filter} | sed 's/[^a-zA-Z0-9]//g'); \
mkdir -pv "${NEWDIR}/${DIR}"; \
time ffmpeg -hide_banner -y -i "$f" -vframes 1 -vf "${filter}" -qscale:v 0 -f image2 "${NEWDIR}/${DIR}/${f%.*}.png"; \
done;
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

=== Сделать линии более гладкими, плавными, подходит для растеризованной векторной графики ===
<pre>
MAX_JOBS=2; \
NEWDIR="meanmedianed-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
time for filter in \
"-statistic Median 3x3" \
"-statistic Median 4x4" \
"-statistic Median 5x5" \
"-statistic Median 6x6" \
"-statistic Median 7x7" \
"-statistic Median 3x8" \
"-statistic Median 8x3" \
; do \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9-]//g'); \
echo "$filter  $filter_str"; \
j=$((j + 1)); n="000000000000${j}"; js=${n:(-6)}; \
/usr/bin/time --format=%e magick "${f}" -auto-orient ${filter} -interlace plane \
-quality 100  -define png:compression-level=0 +repage  -colorspace sRGB  "${IDSTEMPDIR}/${f%.*}-${js}-${filter_str}.png"; \
done; \
/usr/bin/time --format=%e magick -verbose -monitor  -colorspace sRGB  "${IDSTEMPDIR}/"*.* -evaluate-sequence Mean -quality 100 -define png:compression-level=9  -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>
==== Более медленный способ сглаживания ====
<pre>
MAX_JOBS=1; \
MINI=2; MAXI=12; \
ITERATIONS=11; \
NEWDIR="slowmeanshifted-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
time for ((iterator=1;iterator<=ITERATIONS;iterator++)); do \
echo $iterator; \
RND_INT=$(($(shuf -i ${MINI}-${MAXI} -n 1)/2*2)); \
filter=" -enhance -mean-shift ${RND_INT}x${RND_INT}+42% -sigmoidal-contrast 5 "; \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9\.\+-_]//g'); \
echo "$filter  $filter_str"; \
j=$((j + 1)); n="000000000000${j}"; js=${n:(-6)}; \
outfname="${IDSTEMPDIR}/${f%.*}-${filter_str}.jpg"; \
[ ! -f "${outfname}" ] && /usr/bin/time --format=%e magick "${f}" -auto-orient ${filter} -interlace plane \
-quality 100  -define png:compression-level=0 +repage  -colorspace sRGB "${outfname}"  ; \
done; \
/usr/bin/time --format=%e magick -verbose -monitor  -colorspace sRGB  "${IDSTEMPDIR}/"*.* -evaluate-sequence Mean -quality 100 -define png:compression-level=9  -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== Denoise ===
<pre>
MAX_JOBS=3; \
NEWDIR="denoisehard-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
time for filter in \
"-wavelet-denoise 10% -statistic Median 6x6" \
"-statistic Median 1x3" \
"-statistic Median 3x1" \
"-statistic Median 2x3" \
"-statistic Median 3x2" \
"-enhance " \
"-adaptive-blur 6x4 -statistic Median 3x3" \
"-despeckle " \
"-mean-shift 3x3+20%" \
"-mean-shift 4x6+20%" \
"-mean-shift 7x3+20%" \
"-mean-shift 5x5+25%" \
"-mean-shift 9x9+30%" \
; do \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9-]//g'); \
echo "$filter  $filter_str"; \
j=$((j + 1)); n="000000000000${j}"; js=${n:(-6)}; \
/usr/bin/time --format=%e magick "${f}" -auto-orient ${filter} -interlace plane \
-quality 100  -define png:compression-level=0 +repage  -colorspace sRGB  "${IDSTEMPDIR}/${f%.*}-${js}-${filter_str}.png"; \
done; \
/usr/bin/time --format=%e magick -verbose -monitor  -colorspace sRGB  "${IDSTEMPDIR}/"*.* -evaluate-sequence Mean -quality 100 -define png:compression-level=9  -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== Morphology convolutions ===
<pre>
MAX_JOBS=1; \
NEWDIR="Morphology-convolutions-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick  -verbose -monitor  "${f}" -auto-orient  -colorspace sRGB \
-fuzz 15% \
-morphology Smooth "3:  0,0,0  0,1,0  0,0,0" \
-morphology Smooth "2:  1,1 1,-3" \
-interlace plane -quality 100  -define png:compression-level=9 +repage    -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== Сделать фото документов контрастными ===
<pre>
MAX_JOBS=1; \
NEWDIR="lat-contrast-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick  -verbose -monitor  "${f}"  -colorspace sRGB -auto-orient -virtual-pixel mirror \
-enhance -negate -lat 72%x72%+5.3% -negate \
-interlace plane -quality 100  -define png:compression-level=9 +repage    -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== ImageMagick 1-pass ===
<pre>
MAX_JOBS=3; \
NEWDIR="denoise-1pass-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick  -verbose -monitor  "${f}"  -colorspace sRGB -auto-orient \
-wavelet-denoise 10% \
-adaptive-blur 5x5 \
-statistic Median 3x3 \
-mean-shift 12x12+42% \
-enhance \
-interlace plane -quality 100  -define png:compression-level=0 +repage    -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

== Применить imagemagick разные фильтры к изображениям ==
NEWDIR="filtered-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for filter in "-kuwahara 3" "-adaptive-blur 3x1" "-adaptive-blur 3x4" "-adaptive-blur 3x0.1" " -colorspace HSL -channel lightness -equalize -colorspace sRGB "  " -statistic NonPeak 5x5 "  " -statistic Median 7x7 "    "+noise Gaussian -attenuate 0.5" "+noise Impulse" "+noise Laplacian" "+noise Multiplicative" "+noise Poisson" "+noise Random -attenuate 0.1" "+noise Uniform"    ; do DIR=_$(echo ${filter} | sed 's/[^a-zA-Z0-9\+\-\.]//g'); echo mkdir -pv ${DIR};  time for i in *.*; do echo $i; COMMAND=$( echo magick convert "$i"  -auto-orient "${filter}" -antialias -interlace plane -background white -quality 100   +repage  -verbose -monitor "$NEWDIR/${i%.*}-${DIR}.jpg" ); echo $COMMAND; echo -e "\n\n"; time eval "${COMMAND}"; done; done;

=== Один фильтр к каждому изображению ===
<pre>
MAX_JOBS=1; \
NEWDIR="filtered1-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick  -verbose -monitor  "${f}" -auto-orient  -colorspace sRGB \
-rotate 0 \
-modulate 100%,100%,-100% \
+sigmoidal-contrast 4x0% \
-brightness-contrast 10%x15% \
-adaptive-sharpen 0x3 \
-blur 7x0.5 \
-enhance \
-interlace plane -quality 100  -define png:compression-level=9 +repage    -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== Несколько разных фильтров к каждому изображению ===
<pre>
<nowiki>
NEWDIR="filtered-$(date "+%F-%H-%M-%S")"; \
j=1 \
mkdir -pv $NEWDIR; \
time for i in *.*; \
do echo $i; \
time for filter in \
" " \
" \( -clone 0 -normalize \) -compose Blend -define compose:args=-100,200 -composite " \
" -normalize " \
" \( -clone 0 -normalize \) -compose Blend -define compose:args=200,-100 -composite " \
" \( -clone 0 -normalize \) -compose Blend -define compose:args=1000,-900 -composite " \
" \( -clone 0 -normalize \) -compose Blend -define compose:args=10000,-9900 -composite " \
" -equalize " \
" -sigmoidal-contrast 3x0% " \
" +sigmoidal-contrast 3x0% " \
" \( -clone 0 -equalize \) -compose Blend -define compose:args=-100,200 -composite " \
" \( -clone 0 -equalize \) -compose Blend -define compose:args=200,-100 -composite " \
" \( -clone 0 -wavelet-denoise 75.0% \) -compose Blend -define compose:args=-100,200 -composite " \
" \( -clone 0 -enhance -enhance -enhance \) -compose Blend -define compose:args=-100,200 -composite " \
" \( -clone 0 -despeckle -despeckle -despeckle \) -compose Blend -define compose:args=-100,200 -composite " \
" \( -clone 0 -statistic Mean 5x5 \) -compose Blend -define compose:args=-100,200 -composite " \
" \( -clone 0 -statistic Median 5x5 \) -compose Blend -define compose:args=-100,200 -composite " \
" \( -clone 0 -blur 5x5 \) -compose Blend -define compose:args=-100,200 -composite " \
" -statistic Median 5x5 " \
; do DIR=_$(echo ${filter} | sed 's/[^a-zA-Z0-9\+\-\.]//g'); \
echo mkdir -pv ${DIR}; \
j=$((j + 1)); \
n="000000000000${j}"; \
n=${n:(-5)}; \
COMMAND=$( echo magick "$i" -auto-orient "${filter}" -antialias -interlace plane \
-background white -quality 100 +repage -verbose -monitor "$NEWDIR/${n}-${i%.*}-${DIR}.jpg" ); \
echo $COMMAND; echo -e "\n\n"; time eval "${COMMAND}"; \
done; \
done;
</nowiki>
</pre>

=== Рекурсивно применить фильтры к одному изображению в папке ===
<pre>
NEWDIR="filtered-recursive-$(date "+%F-%H-%M-%S")/"; \
image_format="jpg"; \
mkdir -pv $NEWDIR; \
first_file_name=$(ls -1 -p | grep -v / | head -n 1); \
input_file="$first_file_name"; \
j=4289999999; \
range=$(( j % 100 + 1 )); \
time while true; do \
j=$((j - 1)); \
n="000000000000${j}"; \
n=${n:(-10)}; \
output_file="${NEWDIR}/${n}.${image_format}"; \
if [[ $(( "$j" % 11 )) == "0" ]]; then echo ""; suffix=" -spread 14 "; else suffix=""; fi; \
if [[ $(( "$j" % 13 )) == "0" ]]; then echo ""; suffix2=" -roll -11-11 "; else suffix2=""; fi; \
echo -n "$n  "; \
/usr/bin/time --format=%e magick "$input_file" -antialias \
-colorspace sRGB -depth 8 \
-roll +1+1 \
$suffix $suffix2 \
-quality 100 -sampling-factor 4:4:4 \
-define png:compression-level=0 \
+repage "$output_file"; \
input_file="${output_file}"; \
if [[ "$j" -le "0" ]]; then break; fi; \
done;
</pre>

=== Рекурсивно применить апскейл с помощью нейронный сетей и downscale через ImageMagick ===
<pre>
NEWDIR="filtered-recursive-$(date "+%F-%H-%M-%S")/"; \
image_format="png"; \
mkdir -pv $NEWDIR; \
first_file_name=$(ls -1 -p | grep -v / | head -n 1); \
input_file="$first_file_name"; \
temp_file="/dev/shm/recursive_temp-$(date "+%F-%H-%M-%S").png"; \
j=4289999999; \
range=$(( j % 100 + 1 )); \
time while true; do \
j=$((j - 1)); \
n="000000000000${j}"; \
n=${n:(-10)}; \
output_file="${NEWDIR}/${n}.${image_format}"; \
if [[ $(( "$j" % 11 )) == "0" ]]; then echo ""; suffix=" -x "; else suffix=""; fi; \
if [[ $(( "$j" % 7 )) == "0" ]]; then echo ""; suffix2=" -normalize "; else suffix2=""; fi; \
echo -n "     $n      "; \
/usr/bin/time --format=%e magick -verbose -monitor "$input_file" -antialias \
$suffix2 \
-resize 25%x25% \
-quality 100 -sampling-factor 4:4:4 \
-define png:compression-level=9 \
+repage "$temp_file"; \
/usr/bin/time --format=%e realesrgan-ncnn-vulkan -v \
$suffix \
-n models-DF2K_JPEG-x4 \
-i "$temp_file" \
-o "$output_file"; \
input_file="${output_file}"; \
if [[ "$j" -le "0" ]]; then break; fi; \
done;
</pre>

=== Добавить чёрно-белый шум ко всем изображениям ===
<pre>
NEWDIR="noise-added-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; \
time for i in *.*; do echo $i; /usr/bin/time --format=%e magick "${i}" \
\( -clone 0 xc:  -channel G +noise Random -virtual-pixel Tile -blur 0x9 -equalize -separate +channel \)  \
-compose dissolve -define compose:args=2.2% -composite  \
\( -clone 0 xc:  -channel G +noise Random -virtual-pixel Tile -blur 0x1 -equalize -separate +channel \)  \
-compose dissolve -define compose:args=1.5% -composite  \
-quality 100 -interlace Plane -define png:compression-level=9  "PNG24:${NEWDIR}/${i%.*}.png"; \
done;
</pre>
*Клонирование в скобках позволяет создать отдельную копию изображения в памяти
*-separate  -poly "0.25,1, 0.5,1, 0.25,1" - позволяет селать изображение чёрно-белым с заданными весовыми коэффициентами преобразования RGB в Grayscale
* -compose Blend -define compose:args=2%,98% -composite - задаёт настройки смешивания в процентах (двух предыдущих изображений)

=== Сделать изображения контрастными - хорошо для документов ===
<pre>
NEWDIR="lat-composed-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="/dev/shm/lat-TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time for f in *.*; do echo $f;  \
j=0; \
rm -rv "${TEMPDIR}"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
COMMAND=$( echo "/usr/bin/time --format=%e magick \"${f}\" -colorspace sRGB  -auto-orient  -enhance  -interlace plane \
-quality 100 -define png:compression-level=9  +repage \"$TEMPDIR/${f%.*}-enchance.png\"; " ); \
eval "${COMMAND}"; \
time for filter in \
" -negate -lat 75%x75%+3.6% -negate " \
" -negate -lat 75%x72%+4.3% -negate " \
" -negate -lat 75%x70%+5.0% -negate " \
" -negate -lat 74%x75%+5.6% -negate " \
" -negate -lat 74%x71%+6.0% -negate " \
" -negate -lat 73%x75%+7.0% -negate " \
" -negate -lat 73%x74%+8.0% -negate " \
" -negate -lat 73%x72%+9.0% -negate " \
" -negate -lat 73%x70%+10.0% -negate " \
" -negate -lat 72%x75%+11.0% -negate " \
" -negate -lat 72%x73%+12.0% -negate " \
" -negate -lat 72%x70%+13.0% -negate " \
" -negate -lat 71%x74%+14.0% -negate " \
" -negate -lat 71%x73%+15.0% -negate " \
" -negate -lat 71%x71%+16.0% -negate " \
; do \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9\.\+-_]//g'); \
echo "$filter  $filter_str"; \
j=$((j + 1)); n="000000000000${j}"; n=${n:(-6)}; \
COMMAND=$( echo "/usr/bin/time --format=%e magick \"$TEMPDIR/${f%.*}-enchance.png\" -colorspace sRGB  -auto-orient  ${filter} -interlace plane \
-quality 100 +repage \"$TEMPDIR/${f%.*}-${n}-${filter_str}.jpg\"; " ); \
eval "${COMMAND}"; \
done; \
echo rm -v \"$TEMPDIR/${f%.*}-enchance.png\"; \
/usr/bin/time --format=%e magick -verbose  ${TEMPDIR}/*.* -evaluate-sequence Mean -quality 100 -define png:compression-level=9 "$NEWDIR/${f%.*}.png"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";
</pre>

==== Параметры lat в случайном порядке ====
<pre>
NEWDIR="lat-composed-random-$(date "+%F-%H-%M-%S")"; \
MAX_JOBS=1; \
MINX=7; MAXX=8; \
MINY=7; MAXY=8; \
MINZ=7; MAXZ=17; \
ITERATIONS=11; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick "${f}" -colorspace sRGB  -auto-orient  -enhance  -interlace plane \
-quality 100 -define png:compression-level=9 +repage "$TEMPDIR/${f%.*}-enhance.png"; \
time for ((iterator=1;iterator<=ITERATIONS;iterator++)); do \
echo $iterator; \
RNDX=$(($(shuf -i ${MINX}-${MAXX} -n 1)/1)); \
RNDY=$(($(shuf -i ${MINY}-${MAXY} -n 1)/1)); \
RNDZ=$(($(shuf -i ${MINZ}-${MAXZ} -n 1)/1)); \
filter=" -negate -lat  ${RNDX}7%x${RNDY}7%+${RNDZ}% -negate "; \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9\.\+-_]//g'); \
echo "$filter $filter_str"; \
j=$((j + 1)); n="000000000000${j}"; js=${n:(-6)}; \
outfname="${IDSTEMPDIR}/${f%.*}-${RNDZ}-${filter_str}.jpg"; \
[ ! -f "${outfname}" ] && /usr/bin/time --format=%e magick "$TEMPDIR/${f%.*}-enhance.png" -auto-orient ${filter} -interlace plane \
-quality 100 -define png:compression-level=0 +repage -colorspace sRGB "${outfname}" ; \
done; \
/usr/bin/time --format=%e magick -verbose -monitor  -colorspace sRGB  "${IDSTEMPDIR}/"*.* -evaluate-sequence Mean -quality 100 -define png:compression-level=9  -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

== Применить Fred's script ко всем файлам в директории ==
*for script_name in noisecleaner denoise isonoise ; do NEWDIR="${script_name}"; mkdir -pv "${NEWDIR}"; time for i in *.*; do echo "$i-$script_name"; time timeout 600 $script_name "$i" "${NEWDIR}/${i%.*}.png"; done; done;
for i in *.*; do for script_name in  colorboost dominantcolor enhancelab gaussian gaussianedge notch striations trim2detail trim2rect unrotate2 vibrance2 whiteboard xpand whitebalancing  autotone2 shadowhighlight autolevel autogamma retinex  sharpedge binomialedge cameradeblur; do NEWDIR="${script_name}"; mkdir -pv "${NEWDIR}";  echo "$i-$script_name"; time timeout 600 $script_name "$i" "${NEWDIR}/${i%.*}.png"; done; done;

=== "Вытянуть тени" ===
*NEWDIR="shadowhighlight-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do time for script_name in shadowhighlight ; do echo "$i"; timeout 261 shadowhighlight -sa 77 -ha 0 "$i" "${NEWDIR}/${i%.*}.jpg"; done; mv "$i" "computed/"; done; mv -v computed/* ./;
<pre>
NEWDIR="shadowhighlight-gamma-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR-$(date "+%F-%H-%M-%S")"; \
COMPUTEDDIR="COMPUTED-$(date "+%F-%H-%M-%S")";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
NO_DEBUG_IMG=" -comment "; NO_DEBUG_IMG=" "; \
time for i in *.*; do echo $i;  /usr/bin/time --format=%e magick -monitor -verbose \
"${i}" -auto-orient -colorspace sRGB -depth 64 \
-normalize \
\( -clone 0 \( -clone 0 -normalize -modulate 300%,100%,-100% -normalize \) -compose dissolve -define compose:args=67 -composite  \) \
\( -clone 0 \( -clone 0 -gamma 5 -normalize \) -compose dissolve -define compose:args=67 -composite  -modulate 100%,105%,-100%  \) \
\( -clone 0 \( -clone 0 -equalize -modulate 100%,50%,-100% \) -compose dissolve -define compose:args=80 -composite  \) \
\( -clone 0 \( -clone 0 -gamma 1.5 -normalize -clahe 8x8+31337+4! \) -compose dissolve -define compose:args=75 -composite  -modulate 100%,101%,-100%  \) \
\( -clone 0 \( -clone 0 -gamma 1.5 -normalize -clahe 111x111+31337+4! \) -compose dissolve -define compose:args=50 -composite  -modulate 100%,101%,-100%  \) \
-delete 0 \
-write mpr:base_seq \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-base-seq-%02d-$(date "+%F-%H-%M-%S").jpg" \
-delete 0--1 \
 \
mpr:base_seq \
-evaluate-sequence RootMeanSquare \
-normalize \
-write mpr:super00 \
-delete 0--1 \
 \
mpr:base_seq \
-evaluate-sequence max \
-normalize \
-write mpr:super10 \
-delete 0--1 \
 \
mpr:base_seq \
-evaluate-sequence Mean \
-normalize \
-write mpr:super20 \
-delete 0--1 \
 \
mpr:super00 \
mpr:super10 \
mpr:super20 \
mpr:super30 \
mpr:super40 \
mpr:super50 \
mpr:super60 \
mpr:super70 \
mpr:super80 \
mpr:super90 \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-super%02d-$(date "+%F-%H-%M-%S").jpg" \
-evaluate-sequence Mean \
-normalize \
-quality 100 -sampling-factor 4:4:4 -define png:compression-level=0 \
"${NEWDIR}/${i%.*}.png"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";
</pre>

=== CLAHE (Contrast limited adaptive histogram equalization) с сохранением промежуточных файлов и последующим смешиванием ===
<pre>
NEWDIR="CLAHEd-composed-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time for f in *.*; do echo $f;  \
j=0; \
rm -rv "${TEMPDIR}"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time for filter in \
" -normalize " \
" -equalize " \
" -clahe 3x3+1023+3! " \
" -clahe 4x4+1023+3! " \
" -clahe 5x3+1023+3! " \
" -clahe 4x5+1023+3! " \
" -clahe 7x6+1023+3! " \
" -clahe 4x7+1023+3! " \
" -clahe 5x5+1023+2! " \
" -clahe 6x6+1023+5! " \
" -clahe 7x7+1023+8! " \
" -clahe 8x8+1023+8! " \
" -clahe 9x9+1023+8! " \
" -clahe 3x21+1023+3! " \
" -clahe 21x3+1023+3! " \
" -clahe 10x10+1023+8! " \
" -clahe 15x15+1023+12! " \
" -clahe 25x25+1023+17! " \
" -clahe 35x35+1023+21! " \
" -clahe 51x51+1023+19! " \
" -clahe 101x101+1023+19! " \
" -clahe 353x353+1023+19! " \
; do \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9-]//g'); \
echo "$filter  $filter_str"; \
j=$((j + 1)); n="000000000000${j}"; n=${n:(-6)}; \
COMMAND=$( echo "/usr/bin/time --format=%e magick \"${f}\" -colorspace sRGB  -auto-orient ${filter} -interlace plane \
-quality 100 +repage \"$TEMPDIR/${f%.*}-${n}-${filter_str}.jpg\"; " ); \
eval "${COMMAND}"; \
done; \
/usr/bin/time --format=%e magick -verbose -monitor ${TEMPDIR}/*.* -evaluate-sequence RootMeanSquare -quality 100 "$NEWDIR/${f%.*}.jpg"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";
</pre>

=== Исследовать многомерное влияние разных параметров в случайном порядке ===
<pre>
NEWDIR="parameters-multi-cycle-$(date "+%F-%H-%M-%S")"; \
rm -v "$command_file"; rm -v "$command_file2";  \
first_file_name=$(ls -1 -p | grep -v / | head -n 1); \
command_file="do_all_jobs"; command_file2="${command_file}.sh"; \
mkdir -pv $NEWDIR; \
j=1; p1c=0; \
for p1 in \
"-359%" "-258%" "-186%" "-133%" "-96%" "-69%" "-50%" "-36%" "-26%" "-19%" "-14%" "-10%" "-9%" "-8%" "-7%" "-6%" "-5%" "-4%" "-3%" "-2%" "-1%" "-0.718%" "-0.2393%" "-0.0797%" "-0.0265%" "-0.0088%" \
"0%" "0.00886%" "0.02659%" "0.07977%" "0.23933%" "0.718%" "1%" "2%" "3%" "4%" "5%" "6%" "7%" "8%" "9%" "10%" "14%" "19%" "26%" "36%" "50%" "69%" "96%" "133%" "186%"  "258%" "359%" \
; do p1c=$((p1c + 1)); \
p2c=0; \
for p2 in \
-10000 -7183 -5160 -3706 -2662 -1912 -1374 -987 -709 -509 -366 -263 -189 -136 -98 -70 -51 -37 -26 -19 -14 -10 -9 -8 -7 -6 -5 -4 -3 -2 -1 -0.3508 -0.252 -0.181 -0.13 -0.0934 -0.0671 -0.0482 -0.0346 \
0 0.0346 0.0482 0.0671 0.0934 0.13 0.181 0.252 0.3508 1 2 3 4 5 6 7 8 9 10 14 19 26 37 51 70 98 136 189 263 366 509 709 987 1374 1912 2662 3706 5160 7183 10001 \
; do p2c=$((p2c + 1)); \
p3c=0; \
for p3 in \
"" \
; do p3c=$((p3c + 1)); \
p4c=0; \
for p4 in \
"" \
; do p4c=$((p4c + 1)); \
jpad="000000000000${j}"; jpad=${jpad:(-9)}; \
filter=" -clahe ${p1}x${p2}+${p3}${p4} "; \
filter_str="${filter}"; \
filter_str=${filter_str//%/p}; \
filter_str=${filter_str//\!/I_}; \
filter_str=$(echo ${filter_str} | tr '!' '-' ); \
filter_str=$(echo ${filter_str} | sed 's/[^a-zA-Z0-9\.\+-_]//g'); \
echo "$filter  $filter_str"; \
echo -e "magick \"$first_file_name\" ${filter} -comment ${j} -quality 100 \"$NEWDIR/${first_file_name%.*}-${jpad}-${p1c}_${p2c}_${p3c}_${p4c}-${filter_str}-.jpg\"; echo -n '.';" >> "$command_file"; \
cat /dev/zero | head -c 1 >> "$command_file"; \
j=$((j + 1)); \
echo -n " $j "; \
done; \
done; \
done; \
done; \
cat "$command_file" | sort -Rz >> "${command_file2}"; \
chmod +x "${command_file2}"; rm -v "$command_file"; \
time cat "${command_file2}" | xargs --null -I CMD --max-procs=4 bash -c CMD; \
echo "All jobs is done";
</pre>

== Преобразование в jpeg, resize, автоуровни... ==
=== Progressive Jpeg с качеством 94 ===
quality=94; NEWDIR="jpeg-${quality}"; mkdir -pv "$NEWDIR"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick "$i" -quality "$quality" -define jpeg:dct-method=float -interlace JPEG -colorspace sRGB -sampling-factor 4:4:4 -sampling-factor 4:2:0 "${NEWDIR}/${i%.*}.jpg"; done

=== Сделать grayscale jpeg без перекодирования ===
NEWDIR="grayscaled"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e jpegtran  -grayscale -copy all -progressive -optimize -outfile "${NEWDIR}"/"${i%.*}.jpeg" "$i"; mv "$i" "computed/"; done; mv -v computed/* ./; rmdir computed;

=== Сделать прогрессивный jpeg без перекодирования ===
NEWDIR="progressive"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e jpegtran  -copy all -progressive -optimize -outfile "${NEWDIR}"/"${i%.*}.jpeg" "$i"; mv "$i" "computed/"; done; mv -v computed/* ./; rmdir computed;

==== Цикл по разному качеству jpeg ====
<pre>
MAX_JOBS=8; \
NEWDIR="jpeg-vaq-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do echo $f;  \
for qua in `seq 1 1 100 | shuf`; do ( \
quality="0000000${qua}"; quality=${quality:(-3)}; \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick "${f}"  -quality ${quality}  \
-define jpeg:dct-method=float  -interlace JPEG \
-colorspace YCbCr -sampling-factor 4:2:0 \
"${NEWDIR}/${f%.*}-$quality.jpg"; \
#rm -r "${IDSTEMPDIR}/"*.*; \
#mv "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";

</pre>

=== Нормализация, сохранение в отдельную папку с качеством 94%, сохранение обработанных фотографий в папку computed, adaptive-resize для upscale, resize для downscale  ===
*NSIZE='3840x2160!'; NSIZE='100%x100%'; NEWDIR="normalized-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize -resize ${NSIZE}\> -adaptive-resize ${NSIZE}\< -interlace plane -quality 94 -flatten "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;
==== Downscale ====
<pre>
MAX_JOBS=8; \
format="jpeg"; \
quality=75; \
NSIZE='50%x'; NSIZE='1440x1440>'; \
NEWDIR="downscaled-q${quality}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( \
for f in *.*[Gg]; do \
( \
    echo -e "\n\n\n   $f"; \
    /usr/bin/time --format=%e magick "$f" -antialias -filter Lanczos -resize ${NSIZE} +repage \
    -unsharp 1.5x1+0.7+0.02 \
    -strip \
    -type Grayscale -colorspace Gray \
    -type TrueColor -colorspace sRGB \
    -interlace JPEG -quality ${quality} -define jpeg:dct-method=float -interlace JPEG -sampling-factor 4:2:0 \
    -define png:compression-level=9 "${NEWDIR}"/"${f%.*}.${format}"; \
    mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; \
wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

=== Upscale ===
==== realesrgan-ncnn-vulkan x4 ====
NEWDIR="upscaled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e realesrgan-ncnn-vulkan -v -n models-DF2K_JPEG-x4 -i "$i" -o "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
*Опция -x дорисовывает красиво, но очень долго, без неё намного быстрее
*https://habr.com/ru/company/ruvds/blog/579972/
==== Разные модели нейросети realesrgan-ncnn-vulkan протестировать  ====
<pre>
NEWDIR="upscaled-by-realesrgan-ncnn-vulkan-$(date "+%F-%H-%M-%S")"; \
mkdir -pv "${NEWDIR}"; \
for model in \
realesrgan-x4plus-anime realesrgan-x4plus realesrnet-x4plus models-DF2K_JPEG-x4  models-DF2K-x4 \
"realesrgan-x4plus-anime -x " "realesrgan-x4plus -x " "realesrnet-x4plus -x " "models-DF2K_JPEG-x4 -x " "models-DF2K-x4 -x " \
; do time for f in *.*; do echo "    $model $f"; outfile="${NEWDIR}/${f%.*}-${model}.png"; \
mkdir -pv "${NEWDIR}/${model}"; mkdir -pv "${NEWDIR}/${f%.*}";  \
touch "${outfile}"; \
/usr/bin/time --format=%e realesrgan-ncnn-vulkan -v -n $model -i "${f}" -o "${outfile}"; \
ln  --verbose "${outfile}" "${NEWDIR}/${model}/"; ln --verbose "${outfile}" "${NEWDIR}/${f%.*}/"; \
done; done;
</pre>

NEWDIR="upscaled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo " $i "; magick -verbose -monitor  "$i" -filter point -resize 400%x -depth 8 -colorspace sRGB  -quality 100 -define png:compression-level=9 +repage "${NEWDIR}"/"${i%.*}-x4pix.png";   time for x in "" "-x"; do for model in realesrgan-x4plus-anime models-DF2K_JPEG-x4 realesrgan-x4plus realesrnet-x4plus models-DF2K-x4; do echo " $model $x $i"; /usr/bin/time --format=%e realesrgan-ncnn-vulkan -v $x -n $model -i "$i" -o "${NEWDIR}"/"${i%.*}-${model}${x}.png"; done; done; mv "$i" "computed/"; done;  mv -v computed/* ./;

==== Без сглаживания ====
NSIZE='400%x400%'; NEWDIR="scaled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick "$i" -filter point -resize ${NSIZE}    "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;

==== Апскейл Upscale with adaptive-sharpen ====
*NSIZE='3840x2160!'; NSIZE='200%x200%'; NEWDIR="scaled-$(date "+%F-%H-%M-%S")";  mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -verbose -monitor -depth 8 -antialias -normalize -adaptive-resize ${NSIZE} -interlace plane -quality 100 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;

cd "${NEWDIR}";

<pre>
NEWDIR="sharpen-$(date "+%F-%H-%M-%S")"; \
NO_DEBUG_IMG=" -comment "; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*; do echo $i;  /usr/bin/time --format=%e magick -monitor -verbose \
"${i}" -auto-orient -colorspace sRGB -depth 8 \
\( -clone 0 -adaptive-sharpen 3x2 \) \
\( -clone 0 -adaptive-sharpen 7x2 \) \
\( -clone 0 \( -clone 0 -statistic Mean 5x5 \) -compose Blend -define compose:args=-100,200 -composite \) \
\( -clone 0 \( -clone 0 -blur 4x5 \) -compose Blend -define compose:args=-100,200 -composite \) \
-delete 0 \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-%02d-`date +%s%N`.jpg" \
-evaluate-sequence Mean \
-normalize \
-quality 100 -sampling-factor 4:4:4 \
"${NEWDIR}/${i%.*}.jpg"; mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";</pre>

==== Нормализация простая, усиленная ====
<pre>
MAX_JOBS=16; \
NEWDIR="normalized-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for i in *.*; do ( echo "   $i"; magick \
"${i}" -auto-orient -colorspace sRGB -depth 64 \
-normalize \
-sampling-factor 4:2:0 \
-sampling-factor 4:4:4 \
-quality 100 \
"${NEWDIR}/${i%.*}.jpg"; mv -v "$i" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>


<pre>
NEWDIR="2x-normalized-$(date "+%F-%H-%M-%S")"; \
NO_DEBUG_IMG=" -comment "; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*; do echo $i;  /usr/bin/time --format=%e magick -monitor -verbose \
"${i}" -auto-orient -colorspace sRGB -depth 64 \
\( -clone 0 \( -clone 0 -normalize \) -compose Blend -define compose:args=200,-100 -composite \) \
-delete 0 \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-%02d-`date +%s%N`.jpg" \
-evaluate-sequence Mean \
-normalize \
-quality 100 -sampling-factor 4:4:4 \
"${NEWDIR}/${i%.*}.jpg"; mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";
</pre>

==== Нормализация смешенная с исходным изображением ====
NEWDIR="filtered-$(date "+%F-%H-%M-%S")"; TEMPDIR="TEMPDIR"; mkdir -pv $NEWDIR; mkdir -pv $TEMPDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick -monitor -verbose "${i}" -auto-orient    -depth 32 \( -clone 0  -colorspace HSL  -normalize -colorspace sRGB  \) \( -clone 0   -normalize -colorspace sRGB  \)  \( -clone 0  -colorspace  CMYK -normalize -colorspace sRGB  \)  \( -clone 0 -auto-level -colorspace sRGB \)  \( -clone 0 -contrast-stretch 3%x97% -colorspace sRGB \)  -colorspace sRGB +write "/dev/shm/${i%.*}-%02d-`date +%s%N`.jpg" -evaluate-sequence Mean -depth 8 -quality 100  -auto-orient -sampling-factor 4:4:4  -flatten "${NEWDIR}/${i%.*}.jpg"; done;



<pre>
NEWDIR="normalized-$(date "+%F-%H-%M-%S")"; \
NO_DEBUG_IMG=" -comment "; \
NO_DEBUG_IMG=""; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*; do echo $i;  /usr/bin/time --format=%e magick -monitor -verbose \
"${i}" -auto-orient -colorspace sRGB -depth 64 \
 \( -clone 0  -colorspace CMYK  -normalize \) \
 \( -clone 0  -colorspace CMY  -normalize \) \
 \( -clone 0  -colorspace Gray  -normalize \) \
 \( -clone 0  -colorspace HCL  -normalize \) \
 \( -clone 0  -colorspace HCLp  -normalize \) \
 \( -clone 0  -colorspace HSB  -normalize \) \
 \( -clone 0  -colorspace HSL  -normalize \) \
 \( -clone 0  -colorspace HSV  -normalize \) \
 \( -clone 0  -colorspace HWB  -normalize \) \
 \( -clone 0  -colorspace Jzazbz  -normalize \) \
 \( -clone 0  -colorspace Lab  -normalize \) \
 \( -clone 0  -colorspace LCHab  -normalize \) \
 \( -clone 0  -colorspace LCHuv  -normalize \) \
 \( -clone 0  -colorspace LMS  -normalize \) \
 \( -clone 0  -colorspace Log  -normalize \) \
 \( -clone 0  -colorspace Luv  -normalize \) \
 \( -clone 0  -colorspace OHTA  -normalize \) \
 \( -clone 0  -colorspace Rec601YCbCr  -normalize \) \
 \( -clone 0  -colorspace Rec709YCbCr  -normalize \) \
 \( -clone 0  -colorspace scRGB  -normalize \) \
 \( -clone 0  -colorspace sRGB  -normalize \) \
 \( -clone 0  -colorspace xyY  -normalize \) \
 \( -clone 0  -colorspace XYZ  -normalize \) \
 \( -clone 0  -colorspace YCbCr  -normalize \) \
 \( -clone 0  -colorspace YCC  -normalize \) \
 \( -clone 0  -colorspace YDbDr  -normalize \) \
 \( -clone 0  -colorspace YPbPr  -normalize \) \
 \( -clone 0  -colorspace YUV  -normalize \) \
-delete 0 \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-%02d-`date +%s%N`.jpg" \
-colorspace sRGB \
-evaluate-sequence Mean \
-normalize \
-quality 100 -sampling-factor 4:4:4 \
"${NEWDIR}/${i%.*}.jpg"; mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";
</pre>

==== Blur смешанный с исходным изображением ====
<pre>
MAX_JOBS=3; \
echo "$MAX_JOBS" > MAX_JOBS.VALUE; \
NEWDIR="blurred-$(date "+%F-%H-%M-%S")"; \
NO_DEBUG_IMG=" -comment "; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for i in *.*; do ( echo "   $i"; magick \
"${i}" -auto-orient -colorspace sRGB -depth 64 \
\( -clone 0 \) \
\( -clone 0 -adaptive-blur 3x1 \) \
\( -clone 0 -mean-shift 4x4+10% \) \
\( -clone 0 -wavelet-denoise 2.1% \) \
\( -clone 0 -statistic Median 3x3 \) \
\( -clone 0 -enhance \) \
-delete 0 \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-%02d-`date +%s%N`.jpg" \
-evaluate-sequence Mean \
-normalize \
-quality 100 -sampling-factor 4:4:4 -define png:compression-level=0 \
"${NEWDIR}/${i%.*}.png"; mv -v "$i" "$COMPUTEDDIR/"; \
) & \
MAX_JOBS=$(cat MAX_JOBS.VALUE); \
echo "Current jobs: $( jobs -r -p | wc -l ) MAX_JOBS: $MAX_JOBS "; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 0 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
rm -v MAX_JOBS.VALUE; \
echo "All jobs done"; );
</pre>

== Изменение размера ==
=== Циклический сдвиг изображения по горизонтали ===
NEWDIR="rolled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert -verbose -monitor "$i" -depth 64 -antialias -colorspace sRGB  -roll +40%+0 -normalize -interlace JPEG -background white -quality 100 -colorspace sRGB -sampling-factor 4:4:4 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;
=== Скос изображения по вертикали - поднять правый угол наверх ===
Арка:

NEWDIR="arced-waved-skewed-sheared-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick -verbose -monitor "$i" -background transparent -depth 8 -antialias -colorspace sRGB -gravity center  -define trim:edges=north,south -virtual-pixel mirror -virtual-pixel edge -wave "%[fx:max(w,w)*0.03]x%[fx:max(w,w)*-2]" -trim +repage -interlace JPEG -quality 100 -colorspace sRGB -sampling-factor 4:4:4 -define png:compression-level=9 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;

Дуга: 

NEWDIR="waved-skewed-sheared-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick -verbose -monitor "$i" -background transparent -depth 8 -antialias -colorspace sRGB -gravity center  -define trim:edges=north,south -virtual-pixel mirror -virtual-pixel edge -wave "%[fx:max(w,w)*0.03]x%[fx:max(w,w)*-4]" -trim +repage -interlace JPEG -quality 100 -colorspace sRGB -sampling-factor 4:4:4 -define png:compression-level=9 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;


NEWDIR="skewed-sheared-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert -verbose -monitor "$i" -background transparent -depth 8 -antialias -colorspace sRGB -gravity center  -define trim:edges=north,south -virtual-pixel mirror -virtual-pixel edge -shear 0x-1  -trim +repage  -interlace JPEG -quality 100 -colorspace sRGB -sampling-factor 4:4:4 -define png:compression-level=9 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;

=== 25% исходного размера ===
NSIZE='25%x25%'; NEWDIR="downscaled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert "$i" -depth 64 -antialias -colorspace sRGB -resize "${NSIZE}"  -interlace plane -background white -quality 100 -colorspace sRGB -sampling-factor 4:4:4 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;

=== Ресайз в пределах заданного размера, сохраняя пропорции ===
NSIZE='3840x2160'; NEWDIR="resized-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert "$i" -depth 64 -antialias -colorspace sRGB -resize "${NSIZE}" +repage -interlace plane -quality 100 -colorspace sRGB -sampling-factor 4:4:4 -depth 64 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;
=== Ресайт до заданного размера, добавляя фон, созданный на основе изображения ===
==== Размытое и растянутое изображение в качестве фона. Расширить фон ====
NSIZE='1080x1080'; mkdir -pv "computed"; time for i in *.*; do echo $i; NEWDIR="viewported-blur-${NSIZE}-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -fuzz 15% -trim +repage  -filter Lanczos -resize ${NSIZE}  -unsharp 1.5x1+0.7+0.02 +repage \( -clone 0 -resize 0.4x0.4% -resize ${NSIZE}! -blur 0x10 \) +swap -gravity center -compose over -composite +repage -interlace JPEG -define png:compression-level=9 -quality 100 "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;

==== Цикл по разным методам генерации фона ====
NSIZE='1080x1080'; pixel_methods="dither edge mirror random tile background"; mkdir -pv "computed"; time for i in *.*; do echo $i; time for pixel_method in $pixel_methods; do echo $pixel_method; NEWDIR="viewported-${pixel_method}"; mkdir -pv "${NEWDIR}"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -resize ${NSIZE} -gravity center -set option:distort:viewport "%[fx:max(w,h)]x%[fx:max(w,h)]+%[fx:(w-max(w,h))/2]+%[fx:(h-max(w,h))/2]" -virtual-pixel "${pixel_method}" -distort SRT 0 +repage -interlace JPEG -define png:compression-level=9 -quality 100 "${NEWDIR}"/"${i%.*}.png"; done; mv "$i" "computed/"; done; mv -v computed/* ./;

===== Добавить с каждой стороны заданное количество пикселей, генерация фона разными методами =====
pixel_methods="dither edge mirror random tile background"; mkdir -pv "computed"; time for i in *.*; do echo $i; time for pixel_method in $pixel_methods; do echo $pixel_method; NEWDIR="viewported"; mkdir -pv "${NEWDIR}"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -gravity center -virtual-pixel "${pixel_method}"   -set option:distort:viewport "%[fx:w+50]x%[fx:h+50]-25-25"  -distort SRT 0  +repage  -interlace JPEG -define png:compression-level=9 -quality 100 "${NEWDIR}"/"${i%.*}-${pixel_method}.png"; done; mv "$i" "computed/"; done; mv -v computed/* ./;

==== Добавить со всех сторон к изображению, используя разные методы генерации фона в цикле ====
koef="2"; pixel_methods="dither edge mirror random tile background"; mkdir -pv "computed"; time for i in *.*; do echo $i; time for pixel_method in $pixel_methods; do echo $pixel_method; NEWDIR="viewported-${pixel_method}"; mkdir -pv "${NEWDIR}"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -virtual-pixel "${pixel_method}"   -set option:distort:viewport "%[fx:w*$koef]x%[fx:h*$koef]"   -distort SRT "0,0 1,1 0 %[fx:w/$koef],%[fx:h/$koef]"   +repage -interlace JPEG -define png:compression-level=9 -quality 100 "${NEWDIR}"/"${i%.*}.png"; done; mv "$i" "computed/"; done; mv -v computed/* ./;

=== 4x исходного размера без сглаживания ===
NSIZE='400%x'; NEWDIR="scaled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick -verbose -monitor "$i" -antialias -colorspace sRGB -filter point -resize "${NSIZE}"  -interlace JPEG -define png:compression-level=9 -quality 100 -colorspace sRGB -sampling-factor 4:4:4 "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;

=== Рекурсивное изменение размера с искажением ===
*NSIZE='1920x1080!'; prev_file=$(ls -1 -p | grep -v / | head -n 1); echo $prev_file; j=0; while true; do j=$((j+1)); preffix=`printf "%09d" $j`; preffix="${preffix}-" echo "${preffix}"; next_file="${preffix}.png"; /usr/bin/time --format=%e convert "${prev_file}" -antialias -adaptive-sharpen 0x0.9 -resize ${NSIZE} -liquid-rescale "89%x89%" -resize ${NSIZE} -quality 100 ${next_file}; prev_file="${next_file}"; done;

=== Ресайз до 3840x2160! без сохранения пропорций, автоуровни, сохранение в папку computed обработанных файлов ===
NSIZE='200%x200%'; NSIZE='3840x2160!'; NEWDIR="liquid-rescaled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert "$i" -antialias -normalize -liquid-rescale "${NSIZE}"  -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
==== Расайз до квадрата ====
NEWDIR="resized-square-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick -verbose -monitor "$i" -antialias -normalize -liquid-rescale "%[fx:sqrt(w*h)]x%[fx:sqrt(w*h)]!" -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;

=== Сделать объекты на фото больше 2 раза, а фон - меньше ===
*NEWDIR="liquid-rescaled-blured-smaller66"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias  -normalize -blur 0x1  -liquid-rescale "66.666%x66.666%"  -sharpen 0x2    -interlace plane  -quality 100 "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
*NEWDIR="liquid-rescaled-smaller62"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize   -liquid-rescale "161.8%x161.8%" -adaptive-resize "61.8%x61.8%"  -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
*NEWDIR="liquid-rescaled-smaller2"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias  -adaptive-resize "200%x200%" -normalize  -liquid-rescale "50%x50%"   -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
*NEWDIR="liquid-rescaled-bigger2"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize  -liquid-rescale "141.42%x141.42%" -liquid-rescale "141.42%x141.42%" -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
*NEWDIR="liquid-rescaled-bigger2a"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize  -liquid-rescale "158.74%x158.74%" -liquid-rescale "125.9921%x125.9921%" -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;
*NEWDIR="liquid-rescaled-bigger1618"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize -liquid-rescale "161.8%x161.8%"   -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.png"; mv "$i" "computed/"; done; mv -v computed/* ./;

=== Панорамму в маленькую планету преобразовать ===
<pre>
MAX_JOBS=3; \
NEWDIR="tinyplanet-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
j=0; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick  -verbose -monitor  "${f}"  -colorspace sRGB -auto-orient \
-virtual-pixel mirror  \
-virtual-pixel edge  \
-background black \
-roll +50%+0% \
+repage \
-rotate 180 \
+repage \
+distort polar 0 \
+repage \
-interlace plane -quality 100  -define png:compression-level=0 +repage  -define jpeg:dct-method=float -interlace JPEG   -colorspace sRGB  "$NEWDIR/${f%.*}.jpeg"; \
echo rm -rv "${IDSTEMPDIR}/"*.*; \
echo mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== Изменить соотношение сторон изображения, искажая наименее важные объекты на фото ===
<nowiki>
find . -maxdepth 1 -type f -print0 | xargs -0n 1 bash -c 'calc(){ awk "BEGIN { print "$*" }"; }; new_aspect_ratio=`calc "16/16"`; NEWDIR="aspected-${new_aspect_ratio}-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; f="$0"; imagew=`convert "$f" -format %w info:`; echo width=$imagew; imageh=`convert "$f" -format %h info:`; echo height=$imageh; if [ "$imagew" -gt "0" ] && [ "$imageh" -gt "0" ]; then aspect_ratio=`calc "${imagew}/${imageh}"`; if (( $(echo "$new_aspect_ratio > $aspect_ratio" |bc -l) )); then new_w=`calc "$imageh"*$new_aspect_ratio`; new_h="${imageh}"; else new_w="${imagew}"; new_h=`calc "$imagew"/$new_aspect_ratio`; fi; echo "aspect_ration=$aspect_ratio, new_ar=$new_aspect_ratio, w=$imagew, h=$imageh, new_w=$new_w, new_h=$new_h"; /usr/bin/time --format=%e convert "$f" -verbose -monitor -antialias  -liquid-rescale "${new_w}x${new_h}!" -quality 100 -interlace plane "${NEWDIR}/${f}"; else echo "$f is NOT a IMAGE!";  fi; ';
</nowiki>
new_aspect_ratio задаётся в коде

=== Ресайз до 2560x1440, добавление полупрозрачной надписи ===
NEWDIR="with-logo-$(date "+%F-%H-%M-%S")"; pointsize="37"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize -adaptive-resize 2560x1440 -strokewidth 1 -stroke '#FFffFF70' -pointsize "${pointsize}" -font Helvetica -fill '#000000AA' -draw "text 10,${pointsize} Borodin-Atamanov.ru" -flatten  -interlace plane -quality 95 ${NEWDIR}/"${i%.*}.jpg"; done;

=== Автоуровни, сохранение jpeg с качеством 100, потом сжатие до 95% ===
*NEWDIR="jpeg95-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -normalize -interlace plane -background white -quality 100 -flatten ${NEWDIR}/"${i%.*}.jpg"; done; cd "${NEWDIR}";  
jpegoptim *.* --all-progressive --totals  --verbose -m95;

=== Автоуровни, простой ресайз 3840x2160, сохранение jpeg с качеством 100 ===
*sleep 2; NEWDIR="jpeg4k"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -adaptive-resize 3840x2160 -normalize -interlace plane -background white -quality 100 -flatten ${NEWDIR}/"${i%.*}.jpg"; done; cd "${NEWDIR}"; jpegoptim *.* --all-progressive --totals  --verbose -m95;

=== Простой ресайз 750x750, сохранение прогрессивных jpeg с качеством 77 через jpegoptim ===
*sleep 2; mkdir web; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -resize 1000x1000 -auto-level -interlace plane -background white -quality 100 -flatten web/"${i%.*}.jpg"; jpegoptim web/"${i%.*}.jpg" --all-progressive --strip-all --verbose -m77; done;

=== Оптимизация jpeg (все файлы в этой папке) ===
*time jpegoptim *.* --all-progressive --totals  --verbose -m77
=== Преобразовать в jpeg, задать максимальный размер файла ===
MAX_SIZE_KB=4500; NEWDIR="jpeg-${MAX_SIZE_KB}-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick "$i" -quality 100 ${NEWDIR}/"${i%.*}.jpg"; done; cd "${NEWDIR}"; jpegoptim --verbose --totals --all-progressive -S${MAX_SIZE_KB} *.jpg; jpegoptim --verbose --totals --all-normal -S${MAX_SIZE_KB} *.jpg;
=== Поиск нужного качества jpeg-файла, чтобы обеспечить размер не более заданного ===
<pre>
TARGET_SIZE=4999777; \
NEWDIR="jpeg-target_size-${TARGET_SIZE}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="/dev/shm/${NEWDIR}"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do echo $f; \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
mkdir -pv $NEWDIR $TEMPDIR $COMPUTEDDIR $IDSTEMPDIR; 
infile="${IDSTEMPDIR}/${f%.*}-200.png"; \
magick "${f}" -quality 100  \
-colorspace sRGB \
-normalize \
-define png:compression-level=9 \
"${infile}"; \
outfile="${NEWDIR}/${f%.*}.jpg"; \
for qua in `seq 100 -1 1`; \
do \
quality="0000000${qua}"; quality=${quality:(-3)}; \
lastfile="${IDSTEMPDIR}/${f%.*}-$quality.jpg"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
magick "${infile}" -quality ${quality} -comment "${quality}"  \
-define jpeg:dct-method=float  -interlace JPEG \
-sampling-factor 4:4:4 \
-sampling-factor 4:2:0 \
"${lastfile}"; \
lastfilesize=$(stat --printf="%s" "${lastfile}"); \
echo "${quality} ${lastfilesize} ?=? ${TARGET_SIZE}"; \
if [[ TARGET_SIZE -ge lastfilesize ]]; then ln -v "${lastfile}" "${outfile}"; mv -v "${lastfile}" "${outfile}"; break; fi; \
done; \
mv "$f" "$COMPUTEDDIR/"; \
ln -v "${lastfile}" "${outfile}"; mv -v "${lastfile}" "${outfile}"; \
rm --recursive --verbose "${IDSTEMPDIR}"; \
done; \
mv -v "$COMPUTEDDIR"/* ./; \
rm --recursive --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); echo cd "$NEWDIR";
</pre>

=== Найти нужный размера webp-файла, чтобы обеспечить размер не более заданного ===
<pre>
TARGET_SIZE=4999888; \
NEWDIR="webp-target_size-${TARGET_SIZE}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="/dev/shm/${NEWDIR}"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do echo $f; \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
mkdir -pv $NEWDIR $TEMPDIR $COMPUTEDDIR $IDSTEMPDIR; 
infile="${IDSTEMPDIR}/${f%.*}-200.png"; \
magick "${f}" -quality 100  \
-colorspace sRGB \
-normalize \
-define png:compression-level=9 \
"${infile}"; \
outfile="${NEWDIR}/${f%.*}.webp"; \
for qua in `seq 100 -1 1`; \
do \
quality="0000000${qua}"; quality=${quality:(-3)}; \
lastfile="${IDSTEMPDIR}/${f%.*}-$quality.webp"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
cwebp -q $quality -m 6 -sharp_yuv -pass 10 -pre 3 -mt -af \
-alpha_filter best -noalpha \
-metadata xmp -metadata exif \
"${infile}" -o "${lastfile}"; \
lastfilesize=$(stat --printf="%s" "${lastfile}"); \
echo "${quality} ${lastfilesize} ?=? ${TARGET_SIZE}"; \
if [[ TARGET_SIZE -ge lastfilesize ]]; then ln -v "${lastfile}" "${outfile}"; mv -v "${lastfile}" "${outfile}"; break; fi; \
done; \
mv "$f" "$COMPUTEDDIR/"; \
ln -v "${lastfile}" "${outfile}"; mv -v "${lastfile}" "${outfile}"; \
rm --recursive --verbose "${IDSTEMPDIR}"; \
done; \
mv -v "$COMPUTEDDIR"/* ./; \
rm --recursive --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); echo cd "$NEWDIR";
</pre>

=== Бинарный поиск: найти нужный размера webP или jpeg-файла, чтобы обеспечить размер не более заданного ===
<pre>
TARGET_SIZE=$((100*1000-0)); \
TARGET_SIZE=$((5*1000*1000-1)); \
fextension="webp"; \
fextension="jpg"; \
NEWDIR="${fextension}-target_size-${TARGET_SIZE}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="temp-${NEWDIR}"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do echo $f; \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
mkdir -pv $NEWDIR $TEMPDIR $COMPUTEDDIR $IDSTEMPDIR;
infile="${IDSTEMPDIR}/${f%.*}-200.png"; \
magick "${f}" -quality 100  \
-colorspace sRGB \
-normalize \
-define png:compression-level=9 \
"${infile}"; \
outfile="${NEWDIR}/${f%.*}.${fextension}"; \
quasize=(); \
left=1; right=100; mid=$right; \
maxi=25; \
while true; do \
qua=$mid; \
quality="0000000${qua}"; quality=${quality:(-3)}; \
lastfile="${IDSTEMPDIR}/${f%.*}-$quality.${fextension}"; \
mkdir -p "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
case $fextension in \
"webp") \
[ ! -f "${lastfile}" ] && cwebp -quiet -q $quality -m 6 -sharp_yuv -pass 10 -pre 3 -mt -af \
-alpha_filter best -noalpha \
-metadata xmp -metadata exif \
"${infile}" -o "${lastfile}"; \
;; \
"jpg") \
[ ! -f "${lastfile}" ] && magick "${infile}" -quality ${quality} -comment "${quality}"  \
-define jpeg:dct-method=float  -interlace JPEG \
-sampling-factor 4:4:4 \
-sampling-factor 4:2:0 \
"${lastfile}"; \
;; \
*) \
echo -n "unknown" \
break; \
;; \
esac; \
lastfilesize=$(stat --printf="%s" "${lastfile}"); \
quasize[$qua]=$((lastfilesize+0)); \
echo "${quality} ${lastfilesize} ?=? ${TARGET_SIZE}" | tee --append "${IDSTEMPDIR}/log.log"; \
#if left+1==right than break cycle
if (( (right-left) == 1 )); then echo "left and right is too close (left=$left, right=$right), exit cycle" | tee --append "${IDSTEMPDIR}/log.log"; break; fi; \
#if size of the 100% quality file is smaller then target size - we found best file. Stop iterations
if [ $TARGET_SIZE -ge "${quasize[100]}" ]; then echo "if size of the 100% quality file is smaller then target size - we found best file. Stop iterations"; break; fi; \
#if last file size lower than target size: set right value to mid
if [ "${quasize[$qua]}" -ge "$TARGET_SIZE" ]; then right=$((mid)); else left=$((mid)); fi; \
echo q$qua r${right} l$left m$mid s${quasize[$qua]} | tee --append "${IDSTEMPDIR}/log.log"; \
mid=$(((right+left)/2+0)); \
mid=$((mid)); #TODO: change mid formula to now next best quality from jpeg codec properties \
maxi=$((maxi-1)); if (( maxi < 1 )); then break; fi; \
done; \
#lastfile is the best file
echo "${qua} size-1=${quasize[$((qua-1))]} size+1=${quasize[$((qua+1))]}" | tee --append "${IDSTEMPDIR}/log.log";  \
echo "  size:${lastfilesize} ${lastfile}" | tee --append "${IDSTEMPDIR}/log.log"; \
echo "${quasize[@]}" | tee --append "${IDSTEMPDIR}/log.log"; \
for x in "${!quasize[@]}"; do printf "[%q]=%q  \n" "$x" "${quasize[$x]}" | tee --append "${IDSTEMPDIR}/log.log"; done; \
echo mv "$f" "$COMPUTEDDIR/"; \
ln -v "${lastfile}" "${outfile}"; mv -v "${lastfile}" "${outfile}"; \
echo rm --recursive --verbose "${IDSTEMPDIR}"; \
done; \
mv -v "$COMPUTEDDIR"/* ./; \
echo rm --recursive --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); echo cd "$NEWDIR";
</pre>

=== Бинарный поиск: найти нужный размера webp-файла, чтобы обеспечить размер не более заданного ===
<pre>
TARGET_SIZE=$((5*1000*1000-1)); \
NEWDIR="webp-target_size-${TARGET_SIZE}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="temp-${NEWDIR}"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do echo $f; \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
mkdir -pv $NEWDIR $TEMPDIR $COMPUTEDDIR $IDSTEMPDIR;
infile="${IDSTEMPDIR}/${f%.*}-200.png"; \
magick "${f}" -quality 100  \
-colorspace sRGB \
-normalize \
-define png:compression-level=9 \
"${infile}"; \
outfile="${NEWDIR}/${f%.*}.jpg"; \
quasize=(); \
#for qua in `seq 101 -1 0`; do quasize[$qua]=$((TARGET_SIZE+17)); done; \
left=1; right=100; mid=$right; \
maxi=25; \
while (( left != right )); do \
maxi=$((maxi-1)); if (( maxi < 1 )); then break; fi; \
qua=$mid; \
quality="0000000${qua}"; quality=${quality:(-3)}; \
lastfile="${IDSTEMPDIR}/${f%.*}-$quality.webp"; \
mkdir -p "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
[ ! -f "${lastfile}" ] && cwebp -quiet -q $quality -m 6 -sharp_yuv -pass 10 -pre 3 -mt -af \
-alpha_filter best -noalpha \
-metadata xmp -metadata exif \
"${infile}" -o "${lastfile}"; \
lastfilesize=$(stat --printf="%s" "${lastfile}"); \
quasize[$qua]=$((lastfilesize+0)); \
echo "${quality} ${lastfilesize} ?=? ${TARGET_SIZE}" | tee --append "${IDSTEMPDIR}/log.log"; \
#if left+1==right than break cycle
if (( (right-left) == 1 )); then echo "left and right is too close (left=$left, right=$right), exit cycle" | tee --append "${IDSTEMPDIR}/log.log"; break; fi; \
#if size of the 100% quality file is smaller then target size - we found best file. Stop iterations
if [ $TARGET_SIZE -ge "${quasize[100]}" ]; then echo "if size of the 100% quality file is smaller then target size - we found best file. Stop iterations"; break; fi; \
#if last file size lower than target size: set right value to mid
if [ "${quasize[$qua]}" -ge "$TARGET_SIZE" ]; then right=$((mid)); else left=$((mid)); fi; \
echo q$qua r${right} l$left m$mid s${quasize[$qua]} | tee --append "${IDSTEMPDIR}/log.log"; \
mid=$(((right+left)/2+0)); \
mid=$((mid)); #TODO: change mid formula to now next best quality from jpeg codec properties \
#if 
done; \
#lastfile is the best file
echo "${qua} size-1=${quasize[$((qua-1))]} size+1=${quasize[$((qua+1))]}" | tee --append "${IDSTEMPDIR}/log.log";  \
echo "  size:${lastfilesize} ${lastfile}" | tee --append "${IDSTEMPDIR}/log.log"; \
echo "${quasize[@]}" | tee --append "${IDSTEMPDIR}/log.log"; \
for x in "${!quasize[@]}"; do printf "[%q]=%q  \n" "$x" "${quasize[$x]}" | tee --append "${IDSTEMPDIR}/log.log"; done; \
echo mv "$f" "$COMPUTEDDIR/"; \
ln -v "${lastfile}" "${outfile}"; mv -v "${lastfile}" "${outfile}"; \
echo rm --recursive --verbose "${IDSTEMPDIR}"; \
done; \
mv -v "$COMPUTEDDIR"/* ./; \
echo rm --recursive --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); echo cd "$NEWDIR";
</pre>

=== Оптимизировать размер jpeg, задать примерный максимальный размер в килобайтах ===
jpegoptim --verbose --totals --all-progressive -S4500 *.*

=== Преобразовать в jpg, качество 95 ===
*sleep 2; NEWDIR="jpeg-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -auto-level -interlace plane -background white -quality 100 -flatten ${NEWDIR}/"${i%.*}.jpg"; done; cd "${NEWDIR}"; jpegoptim *.* --all-progressive --totals  --verbose -m95;

*Работает с текущей папки
*Качество jpeg 63
*Преобразования размера такое, чтобы общее количество пикселей было 786432
*Авто-уровни
*Авто-поворот
*Размер шрифта 20
*Шрифт Helvetica
*Белый цвет текста
*Текст в левом верхнем углу
*Сохранить в подпапку web в текущей папке

time for d in *; do echo "$d"; cd "$d"; mkdir web; for i in *.*; do convert "$i" -quality 63 -antialias -resize 786432@ -auto-level -auto-orient -pointsize 20 -font Helvetica -fill white -draw "text 10,20 Borodin-Atamanov.ru" web/"$i"; done; cd ..; done;

То же, только создаёт другую папку, складывает в неё все те же папки с теми же именами, только новыми файлами. Показывает что обрабатывает в процессе работы.

mkdir ../b-web; time for d in *; do echo папка "$d"; mkdir ../b-web/"$d"; cd "$d"; for i in *.*; do echo "$i"; convert "$i" -interlace plane -quality 97 -antialias  -resize 400x400  -auto-level -auto-orient -pointsize 20 -font Helvetica -fill white -draw "text 10,20 VKinel.ru" ../../b-web/"$d"/"${i%.*}.jpg"; done; cd ..; done;

*Создать папку web и записывать конвертированные изображения в неё. Размер в пикселях не более 1333000.
mkdir web; time for i in *.*; do convert "$i" -quality 63 -antialias -resize 1333000@ -auto-level web/"$i"; done;

*Создать папку web и записывать конвертированные изображения в неё. Размер в пикселях не более 1333000.
mkdir web; time for i in *.*; do convert "$i" -quality 63 -antialias -resize 1333000@ -auto-level web/"$i"; done;

*Обрабатывает JPG-файлы в текущей папке, делает изменение размера не более 600px с каждой стороны, качество 70, затем накладывает на изображение водяной знак, который берёт из PNG-файла. Складывает результат в папку web
Добавляем логотип в углу исходного изображения

mkdir web; time for i in *.jpg; do echo $i; convert "$i" -resize 600x600 -antialias web/"`basename "$i" .jpg`.png"; composite -quality 70 -gravity southeast -dissolve 50 "0-watermark.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.jpg"; done;

*Тоже, но добавляем логотип слева снизу и справа наверху
mkdir web; time for i in *.jpg; do echo $i; convert "$i" -resize 650x650 -antialias web/"`basename "$i" .jpg`.png"; composite -gravity southwest -dissolve 20 "0-watermark.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.png"; composite -gravity northeast -quality 70 -dissolve 20 "0-watermark.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.jpg"; done;

*Тоже, но Добавляем логотип в трёх местах, в том числе и в средине (2 вида логотипа - большой и маленький)
mkdir web; time for i in *.jpg; do echo $i; convert "$i" -resize 650x650 -antialias web/"`basename "$i" .jpg`.png"; composite -gravity southwest -dissolve 20 "0-watermark.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.png"; composite -gravity center -dissolve 10 "1-watermark.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.png"; composite -gravity northeast -quality 81 -dissolve 20 "0-watermark.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.jpg"; done;

*Тоже, но ещё удаляем промежуточный png-файл, используем абсолютный путь к файлам с логотипам разного размера
mkdir web; time for i in *.jpg; do echo $i; convert "$i" -resize 650x650 -antialias web/"`basename "$i" .jpg`.png";
composite -gravity southwest -dissolve 20 "/media/data/Dropbox/03-spaba.ru/spaba.ru-logos/spaba-logo-glow-100px.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.png"; composite -gravity center -dissolve 10 "/media/data/Dropbox/03-spaba.ru/spaba.ru-logos/spaba-logo-glow-250px.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.png"; composite -gravity northeast -quality 81 -dissolve 20 "/media/data/Dropbox/03-spaba.ru/spaba.ru-logos/spaba-logo-glow-100px.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.jpg"; rm web/"`basename "$i" .jpg`.png"; done;

*Тоже, но добавляем логотип только слева снизу и справа наверху
mkdir web; time for i in *.jpg; do echo $i; convert "$i" -resize 650x650 -antialias web/"`basename "$i" .jpg`.png"; composite -gravity southwest -dissolve 35 "/media/data/Dropbox/03-spaba.ru/spaba.ru-logos/spaba-logo-glow-100px.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.png"; composite -gravity northeast -quality 81 -dissolve 35 "/media/data/Dropbox/03-spaba.ru/spaba.ru-logos/spaba-logo-glow-100px.png" web/"`basename "$i" .jpg`.png" web/"`basename "$i" .jpg`.jpg"; rm web/"`basename "$i" .jpg`.png"; done;

== Пакетно исправляем бочкообразную дисторсию ==
Такая дисторсия получается от объектива GoPro или Xiaomi Yi камеры

mkdir barrel; time for i in *.jpg; do echo "$i"; convert "$i" -quality 100 -antialias -distort barrel "0.06335 -0.18432 -0.13009" -antialias barrel/"$i"; done;

time for i in *.jpg; do echo "$i"; convert "$i" -quality 100 -antialias -distort barrel "0.06335 -0.18432 -0.13009" -antialias "`basename "$i" .jpg`-debarrel.jpg"; done;

== Обрезаем до квадрата ==
format="png"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert "$i" -verbose -monitor -antialias -resize 1920x1080\> -antialias -gravity center -set option:distort:viewport "%[fx:min(w,h)]x%[fx:min(w,h)]+%[fx:max((w-h)/2,0)]+%[fx:max((h-w)/2,0)]" -filter point -distort SRT 0 +repage   -quality 99 "$format/${i%.*}.$format"; done;
== Быстрое преобразование Фурье ==
=== Из исходных изображений ===
NEWDIR="Fast-Fourier-transformed"; NEWDIR2="${NEWDIR}/human-readable"; mkdir -pv "${NEWDIR}";  mkdir -pv "${NEWDIR2}";  mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert -verbose -monitor "$i" -bordercolor '#F0F' -border 3 -depth 16 -fft -antialias -quality 100 -sampling-factor 4:4:4 -define png:bit-depth=16 -define png:compression-level=0  "${NEWDIR}"/"${i%.*}.fft-.png"; convert "${NEWDIR}"/"${i%.*}.fft--0.png" -equalize -quality 100 "${NEWDIR2}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;
=== Обратное преобразование ===
<pre>
NEWDIR="reverse-Fourier-$(date "+%F-%H-%M-%S")/"; \
image_format="png"; \
mkdir -pv $NEWDIR; \
time for f in *.*; do echo $f; \
if [[ ! -f "$first_file" ]]; then first_file="$f"; continue; \
else \
second_file="$f"; echo "first_file=[$first_file], second_file=[$second_file]"; \
time convert -verbose -monitor "$first_file" "$second_file" -ift \
-fuzz 11% -trim +repage \
 -define png:compression-level=0 \
-colorspace sRGB \
"$NEWDIR/${f%%.*}.${image_format}"; \
first_file=""; second_file=""; \
fi; \
done;
</pre>

== Crop до заданного размера ==
<pre>
MAX_JOBS=8; \
NEWDIR="cropped-$(date "+%F-%H-%M-%S")"; \
NO_DEBUG_IMG=" -comment "; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*; do ( echo "   $i"; magick \
"${i}" -auto-orient -colorspace sRGB -depth 64 \
+repage -gravity SouthEast -crop 3840x2160+0+0 +repage \
$NO_DEBUG_IMG +write $NO_DEBUG_IMG \
"${TEMPDIR}/${i%.*}-%02d-`date +%s%N`.jpg" \
-quality 100 -sampling-factor 4:4:4 \
"${NEWDIR}/${i%.*}.jpg"; mv -v "$i" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done";
</pre>

=== Обрезать до заданного соотношения сторон и ресайз до заданного разрешения ===
*format="jpg"; width=3840; height=2160; crop_ratio="${width}:${height}"; resolution="${width}x${height}"; directory="${format}-${resolution}"; mkdir -pv "$directory"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -antialias -auto-orient -gravity center -crop "$crop_ratio" -resize "$resolution" -quality 100 "$directory/${i%.*}.$format"; done;
=== Добавить фоновый цвет до заданного соотношения сторон ===
*format="jpg"; widthbor=2560; heightbor=3200; border=125; width=$((widthbor - border)); height=$((heightbor - border));  resolution="${width}x${height}"; resolutionborder="${widthbor}x${heightbor}";  directory="${format}-${resolutionborder}-${border}"; mkdir -pv "$directory"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -antialias -auto-orient -background '#b2ff88' -gravity center -resize "$resolution" -extent "$resolutionborder" -quality 100 "$directory/${i%.*}.$format"; done;

=== Делает квадратную превьюшечку ===
/usr/bin/time --format=%e convert -size 300x300 001.jpg \
-thumbnail x200 -resize '200x<' -resize 50% \
-gravity center -crop 100x100+0+0 +repage 001.gif
==== Внедрить thumbnail внутрь jpeg файлов ====
<pre>
MAX_JOBS=12; \
NEWDIR="thumbnailed-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
j=0; \
rm -rv "${TEMPDIR}"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
/usr/bin/time --format=%e convert -verbose -monitor -define jpeg:size=300x300 "${f}"  -thumbnail 128x128^ -gravity center -extent 128x128 -strip -interlace none -colorspace YCbCr -sampling-factor 4:2:0 -quality 66 -strip "$TEMPDIR/${f%.*}.jpeg"; \
/usr/bin/time --format=%e exiftool "${f}" "-ThumbnailImage<=$TEMPDIR/${f%.*}.jpeg" -out "$NEWDIR/${f%.*}.jpg"; \
mv -v "$i" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== Обрезать однотонные детали trim:auto-crop, добавить белого фона вокруг ===
<pre>
NEWDIR=border-trim-auto-crop-$(date "+%F-%H-%M-%S"); \
mkdir -pv $NEWDIR; time for i in *.*; do echo $i; \
/usr/bin/time --format=%e magick "${i}" -verbose \
-define trim:edges=north,east,south,west \
-define trim:minSize=35%x35% \
-fuzz 13% \
-gravity center \
-morphology Smooth "2:  1,1 1,-3" \
-shave '%[fx:min(u.w, u.h)*0.017]x%[fx:min(u.w, u.h)*0.017]' \
-trim +repage \
-bordercolor '#FFFF' \
-border '%[fx:min(u.w, u.h)*0.017]x%[fx:min(u.w, u.h)*0.017]' +repage \
-rotate 0 -shear 0x-0 +repage \
-depth 8 -colorspace sRGB -quality 100 -sampling-factor 4:4:4 \
-define png:compression-level=9 "${NEWDIR}/${i%.*}.png"; done;
</pre>
==== Trim обрезать однотонный фон ====
NEWDIR=trim-auto-crop-$(date "+%F-%H-%M-%S"); mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick "${i}" -verbose    -gravity North -crop x99.9% -gravity South -crop x99.9% -gravity West -crop x99.9% -gravity East -crop x99.9% -fuzz 11% -trim +repage -normalize -rotate 0 -shear 0x-0 +repage -depth 8 -colorspace sRGB -quality 100 -sampling-factor 4:4:4 -define png:compression-level=9 "${NEWDIR}/${i%.*}.png"; done;

=== Обрезать заданное количество пикселей сверху и снизу ===
<pre>
NEWDIR=chop-$(date "+%F-%H-%M-%S"); \
mkdir -pv $NEWDIR; time for i in *.*; do echo $i; \
/usr/bin/time --format=%e magick "${i}" -verbose \
-comment "Отрезаем 860 пикселей сверху" \
-gravity north \
-chop x860 \
-comment "Отрезаем 342 пикселей снизу" \
-gravity south \
-chop x342 \
+repage \
-bordercolor '#FFFF' \
-rotate 0 -shear 0x-0 +repage \
-depth 8 -colorspace sRGB -quality 100 -sampling-factor 4:4:4 \
-define png:compression-level=9 "${NEWDIR}/${i%.*}.png"; done;
</pre>

== Обработка всех папок с подпапками, добавление текстового лого ==
time for d in *; do echo "$d"; cd "$d"; mkdir -p ../web/"$d"; for i in *.*; do time convert "$i" -normalize -quality 95 -antialias -resize 500x500\> -pointsize 15 -font Helvetica -fill '#EA0909' -draw "text 10,20 Borodin.in" ../web/"$d"/"$i"; done; cd ..; done;

=== Добавление штрихкодов EAN-13 со всех сторон фото и надписи Borodin.in, конвертация ресайз 750x750 ===
wget borodin.in/code79276570915.gif -O code.gif; 

mkdir ready; mkdir web; mkdir 800; mkdir 1500;   for i in *.jpg; do echo "$i" `date`;

convert "$i" "1work.png";
imagew=`convert "1work.png" -format %w info:`; echo width=$imagew;
imageh=`convert "1work.png" -format %h info:`; echo height=$imageh;
convert "code.gif" -interpolate Nearest -filter point -resize $imagewx$imagew "code-$imagew.gif";
convert "code.gif"  -interpolate Nearest -filter point -resize $imagehx$imageh "code-$imageh.gif";
convert code-$imageh.gif -rotate 90 "code-$imageh.gif";
composite -quality 100 -gravity south "code-$imagew.gif" "1work.png"   "1work.png";
composite -quality 100 -gravity north "code-$imagew.gif" "1work.png"   "1work.png";
composite -quality 100 -gravity west "code-$imageh.gif" "1work.png"   "1work.png";
composite -quality 100 -gravity east "code-$imageh.gif" "1work.png"   "1work.png";
convert "1work.png" -quality 100 -gravity center -pointsize 350 -font Helvetica -fill '#EA090911' -draw "text 1,1 Borodin.in" "1work.png"
convert "1work.png" -quality 100 ready/"`basename "$i" .jpg`-ean.jpg";
convert "1work.png" -resize 1500x1500 -antialias -quality 97 1500/"`basename "$i" .jpg`-1500.jpg";
convert "1work.png" -resize 800x800 -antialias -quality 97 800/"`basename "$i" .jpg`-800.jpg";
done;

=== Сгенерировать изображение из текста ===
*/usr/bin/time --format=%e magick convert -verbose -monitor -antialias -background transparent -fill gray -strokewidth 3 -stroke white -font Arial -size 3840x2160 -gravity Center caption:"Текст на изображении\nА тут - новая строка" "text-4k.png";
*ffmpeg -y -loop 1 -t 5 -f image2 -i text-4k.png -r 30 -vcodec h264 `basename \`pwd\``-.mp4
Сгенерировать видео из этой картинки длительностью 5 секунд

==== Добавить текст, состоящий из полупрозрачных цветных точек пикселей поверх изображения ====
*Работает только с горизонтальными фотографиями
BLEND="#00000084"; READYDIR="texted"; NEWDIR="temp2delete"; mkdir -pv "$NEWDIR"; mkdir -pv "$READYDIR"; time for i in *.*; do echo $i; time magick -verbose -monitor "${i}" -auto-orient -colorspace sRGB -depth 8 PNG32:"${NEWDIR}/${i%.*}-original.png"; time magick -colorspace sRGB -depth 8 -verbose -monitor "${NEWDIR}/${i%.*}-original.png" -size "%[fx:(min(u.w,u.w)*1.000)]x%[fx:(min(u.w,u.w)*1.000)]" -auto-orient -antialias -background transparent -fill "${BLEND}"  -font Arial-Black  -gravity Center caption:"BRVA.RU"  -delete 0  "PNG32:${NEWDIR}/${i%.*}-text-only.png";  time magick -verbose -monitor -gravity center "${i}"  -alpha Transparent "${NEWDIR}/${i%.*}-text-only.png" -composite "PNG32:${NEWDIR}/${i%.*}-text-only.png"; time magick -verbose -monitor -colorspace sRGB -depth 8 -size 16x16 xc: -alpha Transparent  -fill '#FFF' -draw "point 0,0" -fill '#F00' -draw "point 8,0"  -fill '#0F0' -draw "point 0,8" -fill '#00F' -draw "point 4,4"  -fill '#000' -draw "point 8,8"  "PNG32:${NEWDIR}/00000pixels.png"; time magick -colorspace sRGB -depth 8  -verbose -monitor "${NEWDIR}/${i%.*}-text-only.png"  -alpha Transparent -size "%[fx:(u.w*1)]x%[fx:(u.h*1)]" tile:"${NEWDIR}/00000pixels.png" -composite "PNG32:${NEWDIR}/${i%.*}-pattern.png"; time magick  -verbose -monitor  "${NEWDIR}/${i%.*}-original.png" "${NEWDIR}/${i%.*}-pattern.png" -colorspace sRGB -depth 8 "${NEWDIR}/${i%.*}-text-only.png"  -composite  "PNG32:${READYDIR}/${i%.*}.png" ;  done;

==== Добавить текст на изображение, размером с 2/3 от меньшой стороны изображения в нижний правый угол ====
LABEL="VKINEL.RU"; NEWDIR="with-text"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; magick -verbose -monitor -debug "Command, Coder" "$i" -antialias -auto-orient -channel rgba -gravity south-east -gravity north-west -strokewidth 3 -font Arial-Black -background '#ABC0' -stroke '#FFFFFF11' -fill '#00000011' -set 'option:size' '%[fx:min(u.w, u.h)*0.65]x%[fx:min(u.w, u.h)*0.65]' +pointsize label:"${LABEL}" -geometry +30%+3% -composite -quality 100 -define png:compression-level=9 -sampling-factor 4:4:4 "${NEWDIR}/${i%.*}.png"; done;

==== Добавить надпись, текст на изображение, размером с 2/3 от меньшой стороны изображения в нижний левый угол, в правый верхний угол и в центр ====
*LABEL='VKinel.ru\n+79270025759'; OFFSET=" +30%+3% " NEWDIR="with-text-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; magick -verbose -monitor "$i" -antialias -auto-orient -channel rgba -background '#ABC0' -strokewidth 3 -font Arial \
*-stroke '#00009977' -fill '#FFFFFF77' \
*-stroke '#00000007' -fill '#FFFFFF07' \
*-set 'option:size' '%[fx:min(u.w, u.h)*0.65]x%[fx:min(u.w, u.h)*0.65]' +pointsize -gravity center label:"${LABEL}" -composite -gravity north-east label:"${LABEL}" -geometry ${OFFSET} -composite -gravity south-west label:"${LABEL}" -geometry ${OFFSET} -composite -quality 100 -define png:compression-level=9 -sampling-factor 4:4:4 "${NEWDIR}/${i%.*}.png"; done;
==== Добавить текст на фоне полупрозрачной плашки ====
<pre>
LABEL=' I am rich, but I hope \n you like not only my money \n TG,IG: @SlavaFuture '; \
NEWDIR="with-text-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; \
magick -verbose -monitor "$i" +repage -antialias -auto-orient -channel rgba \
-comment "Цвет фона плашки" \
-background '#FFF5' \
-comment "Ширина обводки текста зависит от размера картинки" \
-strokewidth '%[fx:(min(u.w, u.h)*0.001)]' \
-font Arial \
-comment "fill - цвет текста, stroke - цвет обводки текста " \
-fill '#0006' -stroke '#0009' \
-comment "Текст по центру внутри плашки" \
-gravity center \
-comment "Задаётся ширина и высота плашки с текстом" \
-set 'option:size' '%[fx:u.w*0.95]x%[fx:u.h*0.19]' +pointsize \
-gravity center label:"${LABEL}" \
-comment "Текст снизу внутри картинки" \
-gravity south \
-comment "Добавить смешение +2 процента от края картинки" \
-geometry ' +%[fx:int(u.w*0.00)]+%[fx:int(u.h*0.020)] ' \
-composite -quality 100 -define png:compression-level=9 -sampling-factor 4:4:4 "${NEWDIR}/${i%.*}.png"; done; 
</pre>
==== Добавить к разным файлам разный текст на фоне полупрозрачной плашки ====
*Соответствие имени файла и текста задаётся в ассоциативном массиве
<pre>
nbsp=$'\xC2\xA0'; #Non-breakable space \
declare -A labels; \
labels[default]="  Telegram, Instagram: \n @SlavaFuture "; #Текст по-умолчанию \
labels['010']="${nbsp}Telegram, Instagram: \n @SlavaFuture "; \
labels['020']="${nbsp}Open minded "; \
labels['030']="${nbsp}I am aiming to the top "; \
labels['040']="${nbsp}I love hugs and other tactility. "; \
labels['050']="${nbsp}I am rich, \n but I hope you like not \n only my money "; \
labels['055']="${nbsp}I have two higher educations. \n I know 30+ languages \n (both artificial and natural) "; \
labels['060']="${nbsp}I prefer a healthy lifestyle "; \
labels['070']="${nbsp}2 in 1: \n pragmatic & romantic "; \
labels['075']="${nbsp}I am family oriented \n monogamic man "; \
labels['080']="${nbsp}I will go to EU this fall. \n Come with me to \n the brave new life! "; \
labels['090']="${nbsp}Swipe right! "; \
NEWDIR="with-text-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; \
time for f in *.*; do fname="${f%.*}"; fname="${fname:0:3}"; echo $fname; #Только начало имени файла используем для поиска в массиве текстов \
if [ ${labels[${fname}]+_} ]; then echo "  $fname Found"; LABEL="${labels["${fname}"]}"; else echo "  $fname Not found! Use default text"; LABEL="${labels[default]}"; fi; \
magick -verbose -monitor "$f" +repage -antialias -auto-orient -channel rgba \
-comment "Цвет фона плашки" \
-background '#FFF5' \
-comment "Ширина обводки текста зависит от размера картинки" \
-strokewidth '%[fx:(min(u.w, u.h)*0.001)]' \
-font Arial \
-comment "fill - цвет текста, stroke - цвет обводки текста " \
-fill '#0006' -stroke '#0009' \
-comment "Текст по центру внутри плашки" \
-gravity center \
-comment "Задаётся ширина и высота плашки с текстом" \
-set 'option:size' '%[fx:u.w*0.95]x%[fx:u.h*0.19]' +pointsize \
-gravity center label:"${LABEL}" \
-comment "Текст снизу внутри картинки" \
-gravity south \
-comment "Добавить смешение +2 процента от края картинки" \
-geometry ' +%[fx:int(u.w*0.00)]+%[fx:int(u.h*0.020)] ' \
-composite -quality 100 -define png:compression-level=9 -sampling-factor 4:4:4 "${NEWDIR}/${f%.*}.jpeg"; \
done; 
</pre>

== Преобразовать в pdf ==
<pre>
format="pdf"; all_file="$(basename "$(pwd)").pdf"; mkdir -pv "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -units PixelsPerCentimeter -density 90 "$format/${i%.*}.$format"; done; cd "${format}"; time pdfunite *.pdf "${all_file}";
</pre>

=== Соединить все pdf файлы в один ===
<pre>all_file="$(basename "$(pwd)").pdf"; pdfunite *.pdf "${all_file}";</pre>

=== Разделить первый попавшийся pdf-файл на страницы ===
<pre>DIR='pages'; time for i in *.pdf; do echo "$i"; mkdir -pv "$DIR/$i"; pdfseparate "${i}" "$DIR/$i/%05d.pdf"; done;</pre>

*<del>file1=$(ls  -1 | grep -i "\.pdf" | head -n 1); DIR="single-pages-pdf"; COMPUTED_DIR="computed-pdfs"; mkdir -pv "${DIR}"; COMMAND="pdfseparate \"${file1}\" \"${DIR}/pdf-$(date +%s)-%05d.pdf\""; echo "${COMMAND}"; eval "${COMMAND}"; mkdir -pv "${COMPUTED_DIR}";  mv -v "${file1}" "${COMPUTED_DIR}/${file1}";</del>

=== Добавить бинарный файл как вложение к pdf-файлу ===
*pdfattach in.pdf bin.file out.pdf

=== Добавить вложение ко всем pdf-файлам в директории ===
ATTACH_SRC="/home/i/downloads/1v.kdbx"; DIR="pdf-with-attachment"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do TS=$(date +%Y-%m-%d-%H-%M-%S); LINK_NAME="digital-sign-${TS}.kdbx"; ln -v "$ATTACH_SRC" "$LINK_NAME"; echo "Обработка: $i с вложением $LINK_NAME"; pdfattach "$i" "$LINK_NAME" "$DIR/$i"; rm -v "$LINK_NAME"; done

=== Все файлы в директории сделать вложениями в pdf - файл ===
Для работы нужен исходный файл 1.pdf (или создастся пустой pdf-файл)
*NEWDIR="pdf-with-attach"; mkdir -pv "${NEWDIR}"; if [ -s "1.pdf" ]; then mv -v 1.pdf "${NEWDIR}/1.pdf"; else echo "JVBERi0xLjEKJeLjz9MKMSAwIG9iaiAKPDwKL1BhZ2VzIDIgMCBSCi9UeXBlIC9DYXRhbG9nCj4+
CmVuZG9iaiAKMiAwIG9iaiAKPDwKL01lZGlhQm94IFswIDAgNTk1IDg0Ml0KL0tpZHMgWzMgMCBS
XQovQ291bnQgMQovVHlwZSAvUGFnZXMKPj4KZW5kb2JqIAozIDAgb2JqIAo8PAovUGFyZW50IDIg
MCBSCi9NZWRpYUJveCBbMCAwIDU5NSA4NDJdCi9UeXBlIC9QYWdlCj4+CmVuZG9iaiB4cmVmCjAg
NAowMDAwMDAwMDAwIDY1NTM1IGYgCjAwMDAwMDAwMTUgMDAwMDAgbiAKMDAwMDAwMDA2NiAwMDAw
MCBuIAowMDAwMDAwMTQ5IDAwMDAwIG4gCnRyYWlsZXIKCjw8Ci9Sb290IDEgMCBSCi9TaXplIDQK
Pj4Kc3RhcnR4cmVmCjIyMQolJUVPRgo=" | base64 -di > "${NEWDIR}/1.pdf"; fi;  time for i in *.*; do echo $i; pdfattach "${NEWDIR}/1.pdf" "${i}" "${NEWDIR}/2.pdf"; rm -v "${NEWDIR}/1.pdf"; mv -v "${NEWDIR}/2.pdf" "${NEWDIR}/1.pdf"; done;

==== Добавить как вложения все файлы в директории в 1.pdf ====
<pre>
NEWDIR="pdf-with-attach"; mkdir -pv "${NEWDIR}"; mv -v 1.pdf "${NEWDIR}/1.pdf"; time for i in *.*; do echo $i; pdfattach "${NEWDIR}/1.pdf" "${i}" "${NEWDIR}/2.pdf"; rm -v "${NEWDIR}/1.pdf"; mv -v "${NEWDIR}/2.pdf" "${NEWDIR}/1.pdf"; done; 
</pre>

=== Зашифровать все pdf файлы в директории через AES 256 ===
<pre>
MAX_JOBS=1; \
read -s -p "Введите пароль для шифрования: " PDF_PASS; echo; \
NEWDIR="encrypted-pdfs-$(date "+%F-%H-%M-%S")"; \
mkdir -pv "$NEWDIR"; \
time ( for i in *.[Pp][Dd][Ff]; do \
( echo "   Шифрую: $i"; \
qpdf --verbose --progress --keep-files-open=y --password-mode=auto --linearize --remove-restrictions --compress-streams=y --recompress-flate --compression-level=9 --normalize-content=y --encrypt --user-password="$PDF_PASS" --owner-password="$PDF_PASS" --bits=256 -- "$i" "$NEWDIR/$i"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
echo "All jobs done"; ); \
unset PDF_PASS;
</pre>

=== Выгружает все метаданные из PDF через pdftk и exiftool в текстовые файлы ===
<pre>DIR="exported-metadata"; mkdir -pv "$DIR"; \
for f in *.[Pp][Dd][Ff]; do \
echo "$f"; \
pdftk "$f" dump_data output "$DIR/${f%.*}.pdftk.txt"; \
exiftool -v -a -u -g1 -j "$f" > "$DIR/${f%.*}.exiftool.txt"; \
done;</pre>

=== Создает новую директорию и собирает PDF, последовательно вшивая отредактированные метаданные ===
<pre>SRC_DIR="exported-metadata"; NEWDIR="pdf-imported-metadata-$(date "+%F-%H-%M-%S")"; mkdir -pv "$NEWDIR"; \
for f in *.[Pp][Dd][Ff]; do \
echo "$f"; \
cp -v "$f" "$NEWDIR/$f"; \
[[ -f "$SRC_DIR/${f%.*}.pdftk.txt" ]] && pdftk "$NEWDIR/$f" update_info "$SRC_DIR/${f%.*}.pdftk.txt" output "$NEWDIR/tmp_$f" && mv -f "$NEWDIR/tmp_$f" "$NEWDIR/$f"; \
[[ -f "$SRC_DIR/${f%.*}.exiftool.txt" ]] && exiftool -v -m -overwrite_original -json="$SRC_DIR/${f%.*}.exiftool.txt" "$NEWDIR/$f"; \
done;</pre>

=== Собирает сводку метаданных всех PDF в один лог-файл через pdfinfo ===
LOG="all_pdf_metadata.log"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; echo -e "\n=== $i ===" >> "$LOG"; pdfinfo "$i" >> "$LOG"; done

=== Создает подробный текстовый дамп метаданных для каждого PDF через exiftool ===
DIR="exiftool-dumps"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; exiftool -v -G1 "$i" > "{i%.*}.txt"; done

=== Выгружает сырые метаданные в формате для редактирования через pdftk ===
DIR="pdftk-data"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; pdftk "$i" dump_data output "{i%.*}-info.txt"; done

=== Изменяет конкретные теги (Автор, Заголовок) и сохраняет копии через exiftool ===
DIR="pdf-modified"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; exiftool -v -Author="New Author" -Title="Updated Document" -o "$DIR/$i" "$i"; done

=== Безопасно очищает все метаданные и переносит чистые файлы в новую папку через mat2 ===
DIR="pdf-mat2-clean"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; mat2 --verbose "{i%.*}.cleaned.pdf" "$DIR/$i" 2>/dev/null; done

=== Жестко удаляет все возможные метаданные (включая XMP) через exiftool ===
DIR="pdf-exiftool-clean"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; exiftool -v -all:all= -xmp:all= -o "$DIR/$i" "$i"; done

=== Пересоздаёт каждый pdf через Ghostscript чтобы очистить от метаданных ===
DIR="pdf-gs-rebuilt"; mkdir -pv "$DIR"; for i in *.[Pp][Dd][Ff]; do [ -f "$i" ] || continue; echo "$i"; gs -dSAFER -dBATCH -dNOPAUSE -sDEVICE=pdfwrite -sOutputFile="$DIR/$i" "$i"; done

=== RarJpeg - добавить бинарное вложение ко всем jpeg файлам в диркетории ===
<pre>
RARFILE="1v-$(date '+%F-%H-%M-%S').rar"; ln -v "/home/i/downloads/1v.kdbx" "./1v.kdbx"; rar a -m5 -ep "$RARFILE" "./1v.kdbx"; rm -vf "./1v.kdbx";
MAX_JOBS=8; \
format="jpeg"; \
NEWDIR="RarJpeg-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( \
for f in *.[Jj][Pp][Gg] *.[Jj][Pp][Ee][Gg]; do \
( \
    echo "   $f"; \
    cat "$f" "$RARFILE" > "${NEWDIR}/${f%.*}.${format}"; \
    mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; \
wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>
unrar x *.jpeg # Распаковка 

=== Преобразовать html в txt разными способами ===
Прекрасно подходит для экспортированных telegram-чатов
apt -y install lynx 
apt -y install pandoc
<pre>
MAX_JOBS=8; \
format="txt"; \
NEWDIR="convert-${format}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( \
for f in *.[Hh][Tt][Mm][Ll] *.[Hh][Tt][Mm]; do \
( \
    echo "   $f"; \
    # Шаг A: Конвертация в TXT
    lynx -dump -nolist "${f}" > "${NEWDIR}/${f%.*}.$format" ; \
    \
    # Шаг B: Сжатие нескольких пробелов в один
    sed -i 's/ \+/ /g' "${NEWDIR}/${f%.*}.$format"; \
    \
    # 3. ИЗМЕНЕНИЕ: Удаление строки по шаблону + 2 строки ПОСЛЕ
    # Эта версия НЕ удаляет строку ДО.
    perl -i -ne '
      if (/Not included, change data exporting settings to download\./) {
        $skip = 2; # Устанавливаем счетчик пропуска на 2 (для следующих 2 строк)
                   # Сама найденная строка просто не печатается
      } elsif ($skip > 0) {
        $skip--;     # Уменьшаем счетчик и не печатаем эту строку
      } else {
        print;       # Печатаем строку (шаблон не найден, и мы не в режиме пропуска)
      }
    ' "${NEWDIR}/${f%.*}.$format"; \
    \
    # Шаг C: Перемещение исходного HTML
    mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; \
wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>


=== Преобразовать PDF в epub, txt разными способами ===
apt install poppler-utils calibre
Форматы могут быть любыми: txt, epub
Конвертировать можно через pdftotext или ebook-convert
<pre>
MAX_JOBS=1; \
format="txt"; \
NEWDIR="ebook-convert-${format}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.[pP][dD][fF]; do ( echo "   $f"; ebook-convert "${f}" "${NEWDIR}/${f%.*}.$format"  ; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

<pre>
MAX_JOBS=1; \
format="txt"; \
NEWDIR="pdftotext-${format}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.[pP][dD][fF]; do ( echo "   $f"; pdftotext "${f}" "${NEWDIR}/${f%.*}.$format"  ; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

=== Убрать поля из PDF ===
apt install poppler-utils
<pre>
MAX_JOBS=4; \
format="pdf"; \
NEWDIR="crop-${format}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.[pP][dD][fF]; do ( echo "   $f"; pdfcrop --verbose --margins '0 0 0 0' --clip "${f}" "${NEWDIR}/${f%.*}.$format"  ; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

=== Преобразовать в PDF любые офисные форматы ===
<pre>
MAX_JOBS=7; \
format="pdf"; \
NEWDIR="documents-${format}-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.*; do ( echo "   $f"; unoconv -vvv --output "${NEWDIR}/${f%.*}.$format" --doctype document --format $format "${f}" ; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

Увидеть список поддерживаемых форматов:
*unoconv --show

== Преобразовать текстовые файлы в кодировке W1251 в UTF-8 через iconv ==
<pre>
MAX_JOBS=1; \
NEWDIR="documents-UTF8-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="BACKUP"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.*; do ( echo "   $f"; \
cp -v "$f" "$TEMPDIR/"; \
iconv -f WINDOWS-1251 -t UTF-8 "${f}" > "${NEWDIR}/$f"; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; );
</pre>

== Преобразовать в jpeg через guetzli ==
<pre>
QUALITY=84; NEWDIR="guetzli-$QUALITY"; \
TEMPDIR="/dev/shm/temp2delete/"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR" "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*[Gg]; do echo $i;  \
time guetzli --quality $QUALITY --verbose \
"${i}" "${NEWDIR}/${i%.*}.jpeg"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$COMPUTEDDIR"; \
rmdir --verbose "$TEMPDIR"; \
date;
</pre>

== Преобразовать в HEIC, HEIF и обратно в jpeg ==
=== В heic ===
<pre>
QUALITY=77; NEWDIR="heif-$QUALITY"; \
TEMPDIR="/dev/shm/temp2delete/"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR" "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*; do echo $i;  \
time heif-enc --verbose  --no-alpha -q $QUALITY \
"${i}" --output "${NEWDIR}/${i%.*}.heif"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$COMPUTEDDIR"; \
rmdir --verbose "$TEMPDIR"; \
date;
</pre>

=== В Jpeg ===
<pre>
QUALITY=100; NEWDIR="jpeg-$QUALITY"; \
TEMPDIR="/dev/shm/temp2delete/"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR" "$TEMPDIR" "$COMPUTEDDIR"; \
time for i in *.*[Hh][Ee][Ii][Cc]; do echo $i;  \
time heif-convert -q $QUALITY \
"${i}" "${NEWDIR}/${i%.*}.jpeg"; \
time jhead -autorot -v "${NEWDIR}/${i%.*}.jpeg"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$COMPUTEDDIR"; \
rmdir --verbose "$TEMPDIR"; \
date;
</pre>

== Преобразовать в WebP ==
<pre>
QUALITY=74; NEWDIR="webP-$QUALITY"; TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR" "$TEMPDIR" "$COMPUTEDDIR"; \
LOSSLESS=" -near_lossless 0 -lossless -z 9 "; \
LOSSLESS=" "; \
HINTS="  -preset photo -hint photo "; \
HINTS="  -preset text "; \
HINTS=" "; \
time for i in *.*[Gg]; do echo $i;  /usr/bin/time --format=%e \
cwebp ${HINTS} -q $QUALITY -m 6 -sharp_yuv -pass 10 -pre 3 -mt -af \
-alpha_filter best -noalpha \
-metadata xmp -metadata exif -v -progress -print_psnr -print_ssim -print_lsim \
$LOSSLESS \
"${i}" -o "${NEWDIR}/${i%.*}.webp"; \
mv -v "$i" "$COMPUTEDDIR/"; \
done; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR";
</pre>

=== Соединить все файлы в директории в WebP анимацию между кадрами 3333 миллисекунды ===
https://developers.google.com/speed/webp/docs/img2webp
<pre>
first_file_name=$(ls -1 -p | grep -v / | head -n 1); \
QUALITY=71; OUTDIR="webP-$QUALITY"; \
mkdir -pv "$OUTDIR"; \
/usr/bin/time --format=%e /usr/bin/img2webp \
-min_size -loop 0 -v \
-d 3333 -lossy -q $QUALITY -m 6 \
*.* \
-o "${OUTDIR}/${first_file_name%.*}.webp"; 
</pre>

== Добавить фон, созданный из увеличенного изображения ==
*NSIZE='110%x110%'; NEWDIR="jpeg-resize-${RANDOM}"; mkdir -pv "${NEWDIR}"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -adaptive-resize "${NSIZE}" -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}r.png"; composite -quality 100 -gravity center "$i" "${NEWDIR}"/"${i%.*}r.png" "${NEWDIR}"/"${i%.*}f.png"; rm "${NEWDIR}"/"${i%.*}r.png"; done; cd "${NEWDIR}";

== Повернуть изображения ==
=== Повернуть исходя из exif-данных lossless без потерь и перекодирования ===
NEWDIR="lossless-auto-rotated-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e exiftran -a -p -o "${NEWDIR}"/"${i%.*}.jpg" "$i"  "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./; rmdir computed;

=== Попробовать восстановить верный поворот исходя из exif-данных lossless без потерь и перекодирования ===
NEWDIR="lossless-auto-rotated-repair-$(date "+%F-%H-%M-%S")"; EXIFDIR="jsonexif"; mkdir -pv "${NEWDIR}" "${EXIFDIR}"; mkdir -pv "computed"; time for f in *.*; do echo "     $f"; orient=$( /usr/bin/time --format=%e identify -verbose "${f}"  | grep "exif:Orientation" ); orient="${orient: -1}"; jpegtran -copy none -outfile "${NEWDIR}"/"${f%.*}-${orient}.jpg" "${f}"; exiftool -all:all -b -extractEmbedded -json "${f}" > "$EXIFDIR/${f%.*}.json"; sed -i.bak '/Orientation/d; /FileName/d; /SourceFile/d; /FileType/d; /FileTypeExtension/d; /MIMEType/d; /MajorBrand/d; /Directory/d; /ExifToolVersion/d; /FileSize/d; /FileModifyDate/d; /MediaDataSize/d; /MediaDataOffset/d;' "$EXIFDIR/${f%.*}.json"; exiftool -overwrite_original -j+="$EXIFDIR/${f%.*}.json" "${NEWDIR}"/"${f%.*}-${orient}.jpg"; mv "$f" "computed/"; done; mv -v computed/* ./; rmdir computed;

=== Повернуть исходя из exif-данных ===
NEWDIR="rotated-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick "$i" -depth 64 -sampling-factor 4:4:4 -auto-orient -antialias -quality 100 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./; rmdir computed;

=== Повернуть все фотографии горизонтально ===
*NEWDIR="rotated-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert -verbose -monitor "$i" -auto-orient -antialias  -rotate "-90<" -interlace JPEG -background white -quality 100 -depth 64 -sampling-factor 4:4:4 "${NEWDIR}"/"${i%.*}.jpg"; mv "$i" "computed/"; done; mv -v computed/* ./;

=== Повернуть всё вертикально ===
<pre>
MAX_JOBS=5; format="png"; \
NEWDIR="vertical-$(date "+%F-%H-%M-%S")"; \
COMPUTEDDIR="COMPUTED"; \
mkdir -pv "$NEWDIR" "$COMPUTEDDIR"; \
time ( for i in *.*; do \
  if [[ -f "$i" ]]; then \
    ( echo "   $i"; time \
      dims="$(magick "$i" -auto-orient -format "%w %h" info:)" || dims="0 0"; \
      read -r w h <<< "$dims"; \
      if [[ $w -gt $h ]]; then ROT="-rotate 90"; else ROT=""; fi; \
      magick "$i" -verbose -monitor -auto-orient $ROT -set exif:Orientation 1 \
        -depth 8 -colorspace sRGB \
        -background white -alpha remove -alpha off \
        -define png:bit-depth=8 -define png:color-type=6 -define png:compression-level=9 -quality 100 \
         -define jpeg:dct-method=float -interlace JPEG -colorspace sRGB -sampling-factor 4:4:4 \
        "$NEWDIR/${i%.*}.$format"; \
      mv -v "$i" "$COMPUTEDDIR/"; \
    ) & \
    echo "Current jobs: $( jobs -r -p | wc -l )"; \
    if [[ $(jobs -r -p | wc -l) -ge $(( MAX_JOBS - 1 )) ]]; then wait -n; fi; \
  fi; \
done; wait; \
mv -v "$COMPUTEDDIR"/* ./; rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); \
cd "$NEWDIR";
</pre>

== Повернуть на угол ==
*ANGLE='1.5'; NEWDIR="render-images--$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; time for i in *.*; do echo $i; /usr/bin/time --format=%e  convert "$i" -antialias -interlace plane -background '#FFFFFF00' -quality 100 -flatten -rotate $ANGLE "${NEWDIR}"/"${i%.*}.png"; done; mv -v "${NEWDIR}" "images-${ANGLE}-degrees";

== Уменьшить размер изображений в 2 раза ==
*NSIZE='640x360!'; NSIZE='50%x50%'; NEWDIR="jpeg-resize-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -adaptive-resize "${NSIZE}" -interlace plane -background white -quality 100 -flatten "${NEWDIR}"/"${i%.*}.jpg"; done;

== Сделать изображения одинаковой ширины и соединить вместе ==
*WIDTH="1600"; NEWDIR="jpeg-width-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e convert "$i" -antialias -adaptive-resize "${WIDTH}"x -interlace plane -background white -quality 100 ${NEWDIR}/"${i%.*}.jpg"; done; cd "${NEWDIR}"; montage  *.*  -tile 1x155  -geometry +0+0 -quality 100 ../0result.jpg; convert "../0result.jpg" -antialias -adaptive-resize "${WIDTH}" -interlace plane -background white -quality 100 "../0result-q95-width"${WIDTH}".jpg";

=== Добавить разделитель заданного цвета высотой в пол процента от изображения ===
ARGBCOLOR="88cbf2f6" NEWDIR="with-border-${ARGBCOLOR}"; mkdir -pv $NEWDIR; ext=$(ls -1 -p | grep -v / | head -n 1); ext="\*.${ext##*.}"; ext=${ext:3}; echo "${ext}"; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick convert "$i"  -antialias -interlace plane  -background white -quality 100 -gravity north -background  "#${ARGBCOLOR}" -splice 0x0.5% +repage -verbose -monitor  "${NEWDIR}/${i%.*}.${ext}"; done;

=== Просто соединить изображения в один высокий файл ===
NEWDIR="vertical-tile-$(date "+%F-%H-%M-%S")"; mkdir -pv "$NEWDIR"; first_file_name=$(ls -1 -p | grep -v / | head -n 1); /usr/bin/time --format=%e magick montage -verbose -monitor -debug All *.* -tile 1x -geometry +0+0 -interlace JPEG -define png:compression-level=9 -quality 100 "${NEWDIR}/${first_file_name}"

== Скопировать изображение по горизонтали несколько раз ==
WIDTH="3"; IMG="0result.jpg"; CLONES=" ";  time for i in `seq 2 ${WIDTH}`; do echo $i; CLONES=" ${CLONES} +clone "; done; /usr/bin/time --format=%e montage  "${IMG}" ${CLONES} -tile x1  -geometry +0+0 -quality 100 "0result-x${WIDTH}.jpg";

== Разделить высокое узкое изображение на части ==
=== Разделить на 10 частей по высоте ===
NEWDIR="cropped-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; COMMAND=$( echo magick -verbose -monitor -debug All -antialias "$i"  -auto-orient -crop 1x10+0+0@ +repage -interlace plane -define png:compression-level=9 -quality 100  "$NEWDIR/${i%.*}-%06d.png" ); echo $COMMAND; echo -e "\n\n"; time eval "${COMMAND}"; done; 

=== IM 7: разделить на части так, чтобы каждая часть была с соотношением сторон 16x9 ===
*for i in *.*; do NEWDIR="tiled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; /usr/bin/time --format=%e magick "$i" -verbose -monitor -crop "%[fx:(u.h/1)]x%[fx:(u.w/1.777778)]" +repage +repage -define png:compression-level=9 "${NEWDIR}/${i%.*}-%05d.png"; done; 

=== Сохраняет части не более 10000px по ширине и не более 650 px по высоте, нумерует по-порядку. Можно указывать размеры в процентах, а не в пикселях ===
*for i in *.*; do NEWDIR="tiled-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; /usr/bin/time --format=%e convert -verbose -monitor -crop 100000x650 +repage "$i" +repage -define png:compression-level=9 "${NEWDIR}/${i%.*}-%05d.png"; done;
=== Разделить на 128 частей с перехлёстом 256 пикселей ===
NEWDIR="horizontal-cropped-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; COMMAND=$( echo magick -verbose -monitor -debug All -antialias "$i" -auto-orient -crop 128x1+256+0@ +repage -interlace plane -define png:compression-level=9 -quality 100 "$NEWDIR/${i%.*}-%06d.png" ); echo $COMMAND; echo -e "\n\n"; time eval "${COMMAND}"; done;
*NEWDIR="vertical-cropped-$(date "+%F-%H-%M-%S")"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; COMMAND=$( echo magick -verbose -monitor -debug All -antialias "$i" -auto-orient -crop 1x128+0+256@ +repage -interlace plane -define png:compression-level=9 -quality 100 "$NEWDIR/${i%.*}-%06d.png" ); echo $COMMAND; echo -e "\n\n"; time eval "${COMMAND}"; done;

== Разделить изображение на много частей ==


*На 48 частей (8 частей по ширине и 6 частей по высоте):
*Чтобы делить на квадраты, нужно вычислить наибольший общий делитель calc "gcd(width,height)"
<pre>
NEWDIR="cropped-$(date "+%F-%H-%M-%S")"; \
mkdir -pv $NEWDIR; \
time for i in *.*; \
do echo $i; \
COMMAND=$( echo magick -verbose -monitor \
-antialias "$i"  -auto-orient -crop 8x6+0+0@ +repage -interlace plane \
-quality 100 -define png:compression-level=9   "$NEWDIR/${i%.*}-%06d.png" ); \
echo $COMMAND; echo -e "\n\n"; time eval "${COMMAND}"; \
done; 
</pre>

=== Соединить обратно ===
NEWDIR="tiled-$(date "+%F-%H-%M-%S")"; mkdir -pv "$NEWDIR"; first_file_name=$(ls -1 -p | grep -v / | head -n 1); /usr/bin/time --format=%e magick montage -verbose -monitor *.* -tile 8x6 -geometry +0+0 -interlace plane -background white -quality 100 -define png:compression-level=9 "${NEWDIR}/${first_file_name}"

== Посчитать среднее от всех изображений, смешать изображения разными способами ==
*NEWDIR="evaluated-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; time for method in Mean Median Min Max RootMeanSquare Multiply Sum; do first_file_name=$(ls -1 -p | grep -v / | head -n 1);  echo -e  "${method}-${first_file_name}"; time timeout 777 magick -verbose -monitor -debug "Command, Coder"  *.* -evaluate-sequence $method -quality 100 -define png:compression-level=9 +repage "${NEWDIR}/${first_file_name%.*}-${method}.png"; done;

=== Использовать все способы смешивания в цикле для всех изображений ===
NEWDIR="evaluated-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; time for m in `magick -list evaluate`; do echo -e  "\0x32\0x32\0x32\0x32${m}"; first_file_name=$(ls -1 -p | grep -v / | head -n 1); time timeout 777 magick -verbose -monitor *.* -evaluate-sequence $m -quality 100  -define png:compression-level=9 +repage "${NEWDIR}/${first_file_name%.*}-${m}.png"; done;

=== Среднее от трёх случайных изображений из заданной папки ===
DIR="/home/i/wallpappers/source/*"; convert "`shuf -n1 -e ${DIR}`" "`shuf -n1 -e ${DIR}`"  "`shuf -n1 -e ${DIR}`" -evaluate-sequence Mean -quality 100 Mean_$(date "+%F-%H-%M-%S").jpg

=== Соединять три случайные изображения из папки разными методами в бесконечном цикле ===
DIR="/home/i/wallpappers/source/*"; NEWSIZE="3840x2160!"; while true; do echo -e $(date +%F-%H-%M-%S)" New cycle! \n\n\n"; sleep 0.2; time for evaluate in  Min Max Mean Median Subtract Divide Sum PoissonNoise; do echo "${evaluate}"; /usr/bin/time --format=%e convert -verbose -monitor "`shuf -n1 -e ${DIR}`" -adaptive-resize ${NEWSIZE} "`shuf -n1 -e ${DIR}`" -adaptive-resize ${NEWSIZE} "`shuf -n1 -e ${DIR}`" -adaptive-resize ${NEWSIZE} -evaluate-sequence ${evaluate} -adaptive-resize ${NEWSIZE} -quality 100 "${evaluate}-$(date "+%F-%H-%M-%S").jpg"; done; done;
==== Каждый способ объединения применяется к каждому набору случайных изображений ====
<pre>
DIR="/home/i/wallpappers/source/*"; \
NEWSIZE="3840x2160!"; \
while true; \
do echo -e $(date +%F-%H-%M-%S)" New cycle! \n\n\n"; \
sleep 0.2; \
f1=`shuf -n1 -e ${DIR}`;
f2=`shuf -n1 -e ${DIR}`;
f3=`shuf -n1 -e ${DIR}`;
f4=`shuf -n1 -e ${DIR}`;
f5=`shuf -n1 -e ${DIR}`;
time for evaluate in  Mean Median  Max Min  Sum Subtract Multiply Divide PoissonNoise   ; \
do echo "${evaluate}"; \
/usr/bin/time --format=%e convert  -antialias -verbose -monitor \
"${f1}" -adaptive-resize ${NEWSIZE} \
"${f2}" -adaptive-resize ${NEWSIZE} \
"${f3}" -adaptive-resize ${NEWSIZE} \
"${f4}" -adaptive-resize ${NEWSIZE} \
"${f5}" -adaptive-resize ${NEWSIZE} \
-evaluate-sequence ${evaluate} -adaptive-resize ${NEWSIZE}  -normalize -quality 100 "$(date "+%F-%H-%M-%S")-${evaluate}.jpg"; \
done; \
done;
</pre>

=== Посмотреть доступные способы расчёта среднего ===
convert -list evaluate
Выдаёт что-то вроде Abs
Add
AddModulus
And
Cos
Cosine
Divide
Exp
Exponential
GaussianNoise
ImpulseNoise
LaplacianNoise
LeftShift
Log
Max
Mean
Median
Min
MultiplicativeNoise
Multiply
Or
PoissonNoise
Pow
RightShift
RMS
RootMeanSquare
Set
Sin
Sine
Subtract
Sum
Threshold
ThresholdBlack
ThresholdWhite
UniformNoise
Xor

== Преобразовать в другой формат файлов ==
*format="png"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert "$i" -quality 100 "$format/${i%.*}.$format"; done;
== DNG в TIFF или PPM, потом в PNG или JPEG ==
<pre>
MAX_JOBS=4; \
echo "$MAX_JOBS" > MAX_JOBS.VALUE; \
NEWDIR="tifforppmimages"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.*; do ( echo "   $f"; \
dcraw \
-v -q 1 -f -w -6 -p embed -T "${f}"; \
mv -v "$f" "$COMPUTEDDIR/"; \
mv -v "${f%.*}.tiff" "${NEWDIR}/"; \
mv -v "${f%.*}.ppm" "${NEWDIR}/"; \
) & \
MAX_JOBS=$(cat MAX_JOBS.VALUE); \
echo "Current jobs: $( jobs -r -p | wc -l ) MAX_JOBS: $MAX_JOBS "; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 0 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
rm -v MAX_JOBS.VALUE; \
echo "All jobs done"; ); \
cd "$NEWDIR"; \
MAX_JOBS=4; \
echo "$MAX_JOBS" > MAX_JOBS.VALUE; \
NEWDIR="../PNGed/"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.*; do ( echo "   $f"; \
/usr/bin/time --format=%e magick "${f}" \
-modulate 100%,199%,-100% \
-colorspace sRGB  -auto-orient  -interlace plane \
-quality 100 -sampling-factor 4:4:4 -define png:compression-level=0 \
+repage "$NEWDIR/${f%.*}.png"; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
MAX_JOBS=$(cat MAX_JOBS.VALUE); \
echo "Current jobs: $( jobs -r -p | wc -l ) MAX_JOBS: $MAX_JOBS "; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 0 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
rm -v MAX_JOBS.VALUE; \
echo "All jobs done"; ); 
</pre>

== Распознать все изображения и сохранить в txt через Tesseract ==
<pre>
MAX_JOBS=1;
format="txt";
NEWDIR="OCR-${format}-$(date "+%F-%H-%M-%S")";
TEMPDIR="TEMPDIR";
COMPUTEDDIR="COMPUTED";
mkdir -pv "$NEWDIR" "$TEMPDIR" "$COMPUTEDDIR";
time (
  for f in *.*; do
    (
      echo "Processing $f"; 
      tesseract -l eng+rus+esp --psm 1 "$f" "${NEWDIR}/${f%.*}.${format}" ;
      mv -v "$f" "$COMPUTEDDIR/";
    ) & 
    echo "Current jobs: $(jobs -r -p | wc -l)";
    if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi;
  done;
  wait;
  mv -v "$COMPUTEDDIR"/* ./;
  rmdir --verbose "$TEMPDIR";
  rmdir --verbose "$COMPUTEDDIR";
  echo "All jobs done";
);
</pre>

== Преобразовать pdf в png 300 dpi без прозрачности, попытаться обрезать колонтитулы ==
<pre>
MAX_JOBS=2; \
DPI=480; \
NEWDIR="documents-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for f in *.*; do ( echo "   $f"; time \
pdftoppm -png -r $DPI -aaVector yes -aa yes -freetype yes  -thinlinemode solid -forcenum \
-cropbox \
"${f}" "${NEWDIR}/${f%.*}"; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); \
cd $NEWDIR;
</pre>

#Обрезать поля, колонтитулы
<pre>
MAX_JOBS=8; format="png"; \
NEWDIR="crop-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED"; \
mkdir -pv "$NEWDIR" "$TEMPDIR" "$COMPUTEDDIR"; \
time ( for i in *.*; do \
    if [[ -f "$i" ]]; then \
        ( echo "   $i"; time \
        convert -verbose -monitor -depth 8 -colorspace sRGB "$i" \
        -gravity North -crop x99.6% -gravity South -crop x99.6% -gravity West -crop x99.6% -gravity East -crop x99.6% \
        -fuzz 11% -trim +repage -background white -alpha remove -alpha off \
        -depth 8 -define png:bit-depth=8 -define png:color-type=6 -define png:compression-level=9 -quality 100 \
        "$NEWDIR/${i%.*}-%04d.$format"; \
        mv -v "$i" "$COMPUTEDDIR/"; \
        ) & \
        echo "Current jobs: $( jobs -r -p | wc -l )"; \
        if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
    fi; \
done; wait; \
mv -v "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$COMPUTEDDIR"; \
rmdir --verbose "$TEMPDIR"; \
echo "All jobs done"; ); \
cd "$NEWDIR";
</pre>

== Заменить цвета ==
=== Убрать прозрачность ===
Заменить её на фоновый белый цвет
*format="png"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -density 300 "$i"  -background white  -alpha remove  -alpha off -quality 100 "$format/${i%.*}.$format"; done;
=== Заменить белый цвет на прозрачный, а чёрный на 5928e5 ===
*format="PNG24"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor -depth 8 -colorspace sRGB -density 600 "$i" -fuzz 30% -transparent '#FFF' -fill '#5928e5' -opaque '#000' -quality 100 -define png:compression-level=9 +repage "${format}:${format}/${i%.*}.png"; done;

== Преобразовать в TIFF ==
format="tiff"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor "$i"  -colorspace sRGB -quality 100 -depth 16  -compress lzw  "$format/${i%.*}.$format"; done;

== Преобразовать в PNG ==
=== Нормализация в PNG ===
<pre>
MAX_JOBS=4; \
NEWDIR="norma-png-$(date "+%F-%H-%M-%S")"; \
TEMPDIR="TEMPDIR"; COMPUTEDDIR="COMPUTED";  \
time ( for f in *.*; do ( echo $f;  \
IDSTEMPDIR="$TEMPDIR/${f%.*}"; \
mkdir -pv "$NEWDIR"  "$TEMPDIR" "$COMPUTEDDIR" "$IDSTEMPDIR"; \
/usr/bin/time --format=%e magick -verbose "${f}" \
-colorspace sRGB \
+sigmoidal-contrast 4x0% \
-normalize \
+repage -quality 100 -define png:compression-level=9  -colorspace sRGB  "$NEWDIR/${f%.*}.png"; \
rm -rv "${IDSTEMPDIR}/"*.*; \
mv -v "$f" "$COMPUTEDDIR/"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
mv -v  "$COMPUTEDDIR"/* ./; \
rmdir --verbose "$TEMPDIR"; \
rmdir --verbose "$COMPUTEDDIR"; \
echo "All jobs done"; ); cd "$NEWDIR";
</pre>

=== SVG в PNG ===
Сделать белый цвет - прозрачным
*format="PNG24"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor -depth 8 -colorspace sRGB -density 600 "$i" -fuzz 10% -transparent '#FFF' -quality 100 -define png:compression-level=9 +repage "${format}:${format}/${i%.*}.png"; done;
==== Сделать квадратные иконки, добавить прозрачного цвета до квадрата ====
format="PNG24"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor -depth 8 -colorspace sRGB -density 600 "$i" -fuzz 30% -transparent '#FFF' -fill '#bb51cc' -opaque '#000' +repage -background none -gravity center -set option:distort:viewport "%[fx:max(w,h)]x%[fx:max(w,h)]+%[fx:(w-max(w,h))/2]+%[fx:(h-max(w,h))/2]" -virtual-pixel transparent -distort SRT 0 +repage  -quality 100 -define png:compression-level=9 +repage "${format}:${format}/${i%.*}.png"; done;

=== Создать палитры уникальных цветов из всех файлов в директории ===
*dir='palletes'; format="PNG24"; mkdir -pv "$dir"; time for i in *.*; do echo "$i"; time convert -verbose -monitor -depth 8 -colorspace sRGB  "$i" -background black  -unique-colors -crop 128x128  -quality 100 -define png:compression-level=9 +repage -append "${format}:${dir}/${i%.*}.png"; done; cd "$dir";
*indexfname="index.png"; rm -v "$indexfname"; time magick montage -verbose -monitor *.* -tile x1 -geometry +0+0 -quality 100 PNG24:"$indexfname"; time magick convert -verbose -monitor "$indexfname" -background black -unique-colors +dither -colors 4294967296 -unique-colors -crop 100x100 +repage -append -rotate 90 PNG24:"$indexfname";

=== Показать цвета в изображении, начиная с самых популярных ===
*magick  mini.png -define histogram:unique-colors=true -format %c histogram:info:- | sort -n -r

=== 24-bit ===
*format="PNG24"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor -depth 8 -colorspace sRGB -units PixelsPerCentimeter -density 2 "$i" -auto-orient -background white -alpha remove -alpha off  -quality 100 -define png:compression-level=9 +repage  "${format}:${format}/${i%.*}.png"; done;

=== 8-bit ===
*format="PNG8"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient  -colorspace sRGB -depth 8 -colors 256 -type Optimize   -quality 100 +repage  "${format}:${format}/${i%.*}.png"; done;
*bits=8; colors=$((2 ** $bits)); format="PNG${bits}"; DIR="bits${bits}-colors${colors}"; mkdir -pv "$DIR"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient -colorspace sRGB \( -clone 0 -background black -unique-colors +dither -depth ${bits} -colors ${colors} -write mpr:pallete -delete 0 \) -dither Floyd-Steinberg -remap mpr:pallete -depth ${bits} -colors ${colors} -quality 100 -define png:compression-level=9  +repage "${DIR}/${i%.*}.png"; done;
С изменением размера:
*NSIZE='100x100%'; bits=8; colors=$((2 ** $bits)); format="PNG${bits}"; DIR="bits${bits}-colors${colors}"; mkdir -pv "$DIR"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient -colorspace sRGB -filter Lanczos  -resize ${NSIZE} \( -clone 0 -background black -unique-colors +dither -depth ${bits} -colors ${colors} -write mpr:pallete -delete 0 \) -dither Floyd-Steinberg -remap mpr:pallete -depth ${bits} -colors ${colors} -quality 100 +repage -define png:compression-level=9  "${DIR}/${i%.*}.png"; done;

=== 6-bit ===
bits=6; colors=$((2 ** $bits)); format="PNG${bits}"; DIR="bits${bits}-colors${colors}"; PALDIR="palletes"; mkdir -pv "$DIR" "$PALDIR"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor "$i" -colorspace sRGB -background black +dither -unique-colors -posterize ${colors} -colors ${colors} -crop 128x128 -quality 100 -define png:compression-level=9 +repage -append  "PNG24:${PALDIR}/${i%.*}.png"; /usr/bin/time --format=%e magick -verbose -monitor "$i" -auto-orient -colorspace sRGB  -dither Floyd-Steinberg  -remap "${PALDIR}/${i%.*}.png" -colors ${colors} -depth ${bits} -quality 100 -define png:compression-level=9 +repage  -format PNG00 -define png:compression-level=9  "${DIR}/${i%.*}.png"; done;

=== 5-bit ===
bits=5; colors=$((2 ** $bits)); format="PNG${bits}"; DIR="bits${bits}-colors${colors}"; PALDIR="palletes"; mkdir -pv "$DIR" "$PALDIR"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor "$i" -auto-orient -colorspace sRGB \( -clone 0 -background black -unique-colors -write mpr:pallete -delete 0 \) -remap mpr:pallete -colors ${colors} -depth ${bits}   -dither Floyd-Steinberg -quality 100 -define png:compression-level=9 +repage -format PNG00 -define png:compression-level=9  "${DIR}/${i%.*}.png"; done;

=== 4-bit ===
*format="PNG4"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient  -colorspace sRGB -depth 4 -colors 16 -type Optimize  -quality 100 +repage -define png:compression-level=9  "${format}/${i%.*}.png"; done;

=== 3-bit ===
*format="PNG3"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient  -colorspace sRGB -depth 3 -colors 8 -type Optimize   -quality 100 +repage -define png:compression-level=9  "${format}/${i%.*}.png"; done;

=== 2-bit ===
*format="PNG2"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient  -colorspace sRGB -depth 2 -colors 4 -type Optimize   -quality 100 +repage -define png:compression-level=9  "${format}/${i%.*}.png"; done;

=== 1-bit ===
*format="png1"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -auto-orient  -type Optimize -colorspace gray -depth 1 -colors 2  -quality 100 -units PixelsPerCentimeter -density 2 +repage -define png:compression-level=9  "${format}/${i%.*}.png"; done;
*format="png1dithering"; mkdir -p "$format"; time for i in *.*; do echo "$i"; /usr/bin/time --format=%e magick -verbose -monitor "$i" -auto-orient +repage  -colors 2 -depth 1 -type bilevel -units PixelsPerCentimeter -density 2 -define png:compression-level=9 "${format}/${i%.*}.png"; done;

== Оптимизировать размеры всех png файлов в директории ==
*time pngnq -v -s 1 *
Разными способами (варьируя количество цветов в палитре и dithering)
*time for i in *.*; do for colors in 256 128 064 016 004 002; do for dither in f n; do NEWDIR="pngnq-colors=${colors}-dither=${dither}"; mkdir -p "$NEWDIR" >/dev/null; echo "${NEWDIR}/${i}"; cat "${i}" | /usr/bin/time --format=%e time pngnq -Q ${dither} -n ${colors} -s 1 -v > "${NEWDIR}/${i}"; done; done; done;
=== Разное количество бит ===
calc(){ awk "BEGIN { print "$*" }"; }; time for i in *.*; do for depth in 01 02 03 04 05 06 07 08 16; do echo ${i}; colors=`calc "2^${depth}"`; DIR="${depth}-bit"; mkdir -p "${DIR}"; /usr/bin/time --format=%e convert -verbose -monitor "$i" -type Optimize -colorspace sRGB -depth ${depth} -colors ${colors} +dither -quality 100 +repage "${DIR}/${i%.*}.png"; done; done;

== Сохранить файлы с индексированной паллитрой, сохранить разные варианты в pdf и объединить для удобного сравнения ==
*time for i in *.*g; do for param in " -depth 8 -colors 256 -type TrueColorAlpha " " -depth 8 -colors 256  -type Optimize " " -depth 4 -colors 16  -type ColorSeparationAlpha " " -depth 3 -colors 8 -type Optimize  " " -depth 1 -colors 2  -type bilevel " ; do NEWDIR="${param}"; NEWDIR=$(echo ${NEWDIR} | sed 's/[^a-zA-Z0-9]//g'); echo mkdir -p "$NEWDIR"; echo "${NEWDIR}-${i}"; /usr/bin/time --format=%e convert -verbose -monitor +repage "${i}" ${param} +repage +dither "${NEWDIR}-${i%.*}.pdf"; done; done; time pdfunite *.pdf all.pdf

== Создать html галерею с отображением изображений ==
*{ echo "<style>.js-smartphoto {display: block; float:left; display: block;} .js-smartphoto:nth-child(30n+1) {clear: both;}  .image-class {max-width:100px;} </style>"; for f in $(ls -1 --hide=*.htm); do echo "<a href='${f}' target='_blank' class='js-smartphoto'><img class='image-class' src='${f}'></a>";  done; } > 00000-index.htm
== Создать html галерею с изображениями для печати в pdf ==
<pre>
all_file="$(basename "$(pwd)")"; \
{ HTML=$(cat <<"END_HEREDOC"
<style>
@media print {
  @page {
    margin: 0 0 0 0;
    padding: 0 0 0 0;
  }
}

* {
  margin: 0 0 0 0;
  padding: 0 0 0 0;
}

.js-smartphoto {
  display: block;
  page-break-inside: avoid;
  page-break-after: always;
  vertical-align: middle;
  text-align: center;
}

.image-class {
  max-width: 99.1vw;
  max-height: 99.1vh;
}
</style>
END_HEREDOC
)
echo "${HTML}"; \
for f in $(find . -maxdepth 1 -not -type d -not -name "*.htm" -not -name "*.pdf" | sort); \
do \
echo "<a href='https://go.brva.ru/?author=eu@Borodin-Atamanov.ru&file=${f}' target='_blank' class='js-smartphoto'><img class='image-class' src='${f}'></a>"; \
done; } > "${all_file}.htm"; \
chromium-browser --headless --disable-gpu --print-to-pdf-no-header --print-to-pdf "${all_file}.htm"; \
mv -v "output.pdf" "${all_file}.pdf";
</pre>

=== Зайти в каждую директорию и создать pdf файлы ===
<pre>
BDIR="$(pwd)"; READYDIR="${BDIR}/dir2pdf-$(date "+%F-%H-%M-%S")"; mkdir -p "${READYDIR}/pdf";  mkdir -p "${READYDIR}/htm"; \
time for dir in */ ; do echo "$dir"; cd "$dir"; \
dir2pdf; \
mv -v *.pdf "${READYDIR}/pdf/"; \
mv -v *.htm "${READYDIR}/htm/"; \
cd "${BDIR}"; done;
</pre>

== Зашифровать и расшифровать изображения ==
*PASS="secret"; echo "${PASS}" > PASS.bin;  NEWDIR="ciphered"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick -colorspace sRGB "${i}" -encipher "PASS.bin" -quality 100 -auto-orient -sampling-factor 4:4:4 -flatten -depth 8 -type TrueColor -verbose -monitor -verbose -monitor "${NEWDIR}/${i%.*}.png"; done;
*PASS="secret"; echo "${PASS}" > PASS.bin;  NEWDIR="deciphered"; mkdir -pv $NEWDIR; time for i in *.*; do echo $i; /usr/bin/time --format=%e magick "${i}" -decipher "PASS.bin" -quality 100 -auto-orient -sampling-factor 4:4:4 -flatten -verbose -monitor -verbose -monitor "${NEWDIR}/${i%.*}.jpg"; done;

== Применить различные resize-фильтры ==
*OUTDIR="resized-filters"; mkdir -p "$OUTDIR"; time for i in *.*g; do time for filter in `convert -list filter`; do NEWDIR="filter=${filter}"; echo mkdir -p "$NEWDIR" >/dev/null; echo "${NEWDIR}/${i}"; /usr/bin/time --format=%e convert -verbose -monitor -filter ${filter}  "${i}" -resize 20% "${OUTDIR}/${NEWDIR}-${i%.*}.png"; done; done;*OUTDIR="resized-filters"; mkdir -p "$OUTDIR"; time for i in *.*g; do time for filter in `convert -list filter`; do NEWDIR="filter=${filter}"; echo mkdir -p "$NEWDIR" >/dev/null; echo "${NEWDIR}/${i}"; /usr/bin/time --format=%e convert -verbose -monitor -filter ${filter}  "${i}" -resize 500% "${OUTDIR}/${NEWDIR}-${i%.*}.png"; done; done;

== Получить информацию о файлах изображений ==
for i in *.*; do magick identify -verbose "${i}"; done;

== Чтобы узнать какие шрифты поддерживает ImageMagick ==
 convert -list font
 convert -list font | grep Arial

== Экспорт и импорт exif из фотографий, видео, pdf документов ==
=== Показать некоторые exif-даннные ===
*time for i in *.*; do echo $i; { echo "digital-artist@Borodin-Atamanov.ru"; exiftool -veryShort "${i}" | grep -E 'ExposureTime|SubSecModifyDate|GPSAltitude|GPSLatitude|GPSLongitude'; } | grep -v -E 'Ref|GPSAltitudeRef'; done;

=== Установить DPI разрешение для печати PNG ===
<pre>
RES=72; #pixels per meter \
MAX_JOBS=4; \
NEWDIR="new-DPI/"; \
#mkdir -pv "$NEWDIR"; \
time ( for i in *.*; do ( echo "   $i"; \
exiftool \
-XResolution="${RES}" -YResolution="${RES}" \
-PixelsPerUnitX="${RES}" -PixelsPerUnitY="${RES}" \
-Artist='Borodin-Atamanov.ru' \
-Copyright='Borodin-Atamanov.ru©' \
-By-line='Borodin-Atamanov.ru' \
-Credit='Borodin-Atamanov.ru' \
-Contact='digital-artist@Borodin-Atamanov.ru' \
'-xmp-xmprights:marked=1' \
-TargetPrinter="${i%.*}" \
-overwrite_original "${i}"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
echo "All jobs done"; );
</pre>

=== © Добавить отметку об авторстве и исходном имени файла в exif ===
<pre>
MAX_JOBS=16; \
NEWDIR="jsonexif/"; \
mkdir -pv "$NEWDIR"; \
time ( for i in *.*; do ( echo "   $i"; \
exiftool \
-Artist='Borodin-Atamanov.ru' \
-Copyright='Borodin-Atamanov.ru©' \
-By-line='Borodin-Atamanov.ru' \
-Credit='Borodin-Atamanov.ru' \
-Contact='digital-artist@Borodin-Atamanov.ru' \
'-xmp-xmprights:marked=1' \
-TargetPrinter="${i%.*}" \
-overwrite_original "${i}"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
echo "All jobs done"; );
</pre>

=== Экспорт exif метаданных в json-файлы ===
<pre>
MAX_JOBS=16; \
NEWDIR="jsonexif/"; \
mkdir -pv "$NEWDIR"; \
time ( for i in *.*; do ( echo "   $i"; \
exiftool -all:all -q --binary -extractEmbedded -struct -json "${i}" > "$NEWDIR/${i%.*}.json"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
echo "All jobs done"; );
cd "${NEWDIR}";
echo "Удаление лишних строк из exif-данных в json файлах";
time for i in *.json; do echo "$i";
cp "$i" "${i}.backup"; \
sed -i.bak '
/FileName/d
/SourceFile/d
/Directory/d
/MajorBrand/d
/FileType/d
/FileTypeExtension/d
/MIMEType/d
/ExifToolVersion/d
/FileSize/d
/FileModifyDate/d
/MediaDataSize/d
/MediaDataOffset/d
/FilePermissions/d
/FileAccessDate/d
/FileInodeChangeDate/d
/PDFVersion/d
/CreateDate/d
/ModifyDate/d
' "$i";
done;
cd ..
</pre>

=== Импорт exif-данных из json-файлов в файлы ===
<pre>
MAX_JOBS=16; \
NEWDIR="exif-updated-$(date "+%F-%H-%M-%S")"; \
mkdir -pv "$NEWDIR"; \
time ( for i in *.*; do ( echo "   $i"; \
exiftool -v -json="jsonexif/${i%.*}.json" -o "$NEWDIR/${i}" "${i}"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
echo "All jobs done"; );
</pre>

=== Записать определённую дату в метаданные всех файлов в директории ===
<pre>
MAX_JOBS=16; \
FIXED_DATE="2037:09:23 11:04:20"; \
T_DATE="${FIXED_DATE//:/}"; T_DATE="${T_DATE/ /}"; TOUCH_DATE="${T_DATE:0:12}.${T_DATE:12:2}"; \
NEWDIR="new_dates-$(date "+%F-%H-%M-%S")"; \
mkdir -pv "$NEWDIR"; \
time ( for i in *.*; do ( echo "   $i"; \
exiftool -m -q -Time:All="$FIXED_DATE" -o "$NEWDIR/${i}" "${i}"; \
touch -a -m -t "$TOUCH_DATE" "$NEWDIR/${i}"; \
) & \
echo "Current jobs: $( jobs -r -p | wc -l )"; \
if [[ $(jobs -r -p | wc -l) -ge $(( $MAX_JOBS - 1 )) ]]; then wait -n; fi; \
done; wait; \
echo "All jobs done"; );
</pre>

=== Написать некоторые exif данные текстом поверх каждой фотографии ===
NEWDIR="GPStext"; mkdir -pv $NEWDIR;  time for i in *.*; do echo $i; { echo -e "\ndigital-artist@Borodin-Atamanov.ru"; exiftool -veryShort "${i}" | grep -E 'ExposureTime|SubSecModifyDate|GPSAltitude|GPSLatitude|GPSLongitude'; } | grep -v -E 'Ref|GPSAltitudeRef'| magick convert  "$i" -auto-orient -channel rgba -gravity north-west -strokewidth 1 -pointsize 77 -font Helvetica -background '#ABC0' -stroke '#000F' -fill '#FFFF'  label:@-   -composite -verbose -monitor -quality 100 -sampling-factor 4:4:4 "${NEWDIR}/${i}"; done;

=== Написать имя файла в виде текста ===
*NEWDIR="with-text"; mkdir -pv $NEWDIR;  time for i in *.*; do echo $i; { echo -e "\n${i%.*}"; } | magick convert  "$i" -auto-orient -channel rgba -gravity north-west -strokewidth 1 -pointsize 47 -font Helvetica -background '#ABC0' -stroke '#FFFF' -fill '#000F'  label:@-   -composite -verbose -monitor -quality 100 -sampling-factor 4:4:4 "${NEWDIR}/${i%.*}.jpg"; done;
=== Дописать в конец каждого файла повторяющиеся байты до достижения заданного размера ===
TGSIZE=5000000; NEWDIR="padded-$(date "+%F-%H-%M-%S")"; mkdir -pv "${NEWDIR}"; mkdir -pv "computed"; timeout 1 yes "Borodin-Atamanov.ru" | tr '\r\n' ' ' > 'pad'; sync;  time for f in *.*; do echo ${f}; cp -v "${f}" "${NEWDIR}/${f}"; fsize=$(stat --printf="%s" "${f}"); countnewbytes=$((TGSIZE - fsize)); dd if='pad' of="${NEWDIR}/${f}" bs=1 count="${countnewbytes}" seek="${fsize}" conv=notrunc; mv "$f" "computed/"; done; mv -v computed/* ./; echo rm -v 'pad'; echo rm -v "${NEWDIR}/pad";

== policy.xml ==
*magick -list policy
*/etc/ImageMagick-6/policy.xml

<pre>
<nowiki>

<policymap xmlns="">
<policy domain="resource" name="temporary-path" value="/tmp"/>
<policy domain="resource" name="memory" value="4GiB"/>
<policy domain="resource" name="map" value="4GiB"/>
<policy domain="resource" name="width" value="10KP"/>
<policy domain="resource" name="height" value="10KP"/>
<policy domain="resource" name="list-length" value="128"/>
<policy domain="resource" name="area" value="100MP"/>
<policy domain="resource" name="disk" value="16EiB"/>
<policy domain="resource" name="file" value="768"/>
<policy domain="resource" name="thread" value="16"/>
<policy domain="resource" name="throttle" value="0"/>
<policy domain="resource" name="time" value="3600"/>
<policy domain="coder" rights="none" pattern="MVG" />
<policy domain="delegate" rights="none" pattern="HTTPS" />
<policy domain="path" rights="none" pattern="@*" />
<policy domain="cache" name="memory-map" value="anonymous"/>
<policy domain="cache" name="max-memory-request" value="256MiB"/>
<policy domain="cache" name="synchronize" value="True"/>
<policy domain="cache" name="shared-secret" value="passphrase" stealth="true"/>
<policy domain="system" name="shred" value="2"/>
<policy domain="system" name="precision" value="6"/>

 <policy domain="coder" rights="read|write" pattern="{HTTP,HTTPS,MVG,PS,EPS,PDF,XPS}" />
</policymap>
</nowiki></pre>

== Сохранить все списки ImageMagick в текстовые файлы ==
<nowiki>
DIR="ImageMagick.list"; time for entity in `magick -list list`; do echo $entity; mkdir -p "$DIR"; magick -list "$entity" >"$DIR/$entity.txt"; done;
</nowiki>
== Переменные в ImageMagick ==
<pre>
magick wizard:  \
-set option:wizsize '%wx%h' \
-delete 0                   \
-size '%[wizsize]'          \
xc:blue                     \
blue.png
</pre>

== См. также ==
*[[Как подготовить фотографии для социальных сетей]]


[[Категория:Как]]
[[Категория:Linux]]
[[Категория:imagemagick]]
[[Категория:Convert]]
[[Категория:Изображения]]
[[Категория:Обработка изображений]]
[[Категория:Bash]]
[[Категория:Пакетная обработка]]
[[Категория:Ubuntu]]
[[Категория:Convert]]
[[Категория:Консоль]]
[[Категория:Фото]]
[[Категория:Фотографии]]
[[Категория:Изображения]]
[[Категория:Обработка изображений]]
[[Категория:Социальные сети]]
[[Категория:Web]]
[[Категория:WWW]]
[[Категория:jpg]]
[[Категория:Jpeg]]
[[Категория:Codec]]
[[Категория:Codecs]]
[[Категория:Конвертер]]
[[Категория:Конвертирование]]
[[Категория:Xiaomi Yi]]
[[Категория:Barrel]]
[[Категория:Дисторсия]]
[[Категория: Debarrel]]
[[Категория: Убрать искажение]]
[[Категория: Imagemagick]]
