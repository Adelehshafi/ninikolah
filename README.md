# Ninikolah: a hat shop for children

A bilingual storefront demo with a 3D hat you can turn and recolor, and sizing by head measurement.

**Live demo:** https://adelehshafi.github.io/ninikolah/ (in Persian: https://adelehshafi.github.io/ninikolah/?lang=fa)

![Home page with the 3D hat](docs/home.jpg)
![Shopping by age and collection](docs/products.jpg)

## The business problem

Parents return children’s hats because the size was a guess, and flat photos do not show the shape.

## What you can try

- Turn the 3D hat and change its color
- Find the right size from age or head circumference
- Browse collections, save favorites, and fill the cart
- English and Persian, light and dark

## Engineering notes

- The hat is a 3D model you can turn and recolor.
- Text typed by visitors is escaped before it is shown.
- The cart stays in this browser (`localStorage`), and the shop still works when storage is blocked.
- Prices are stored in one currency and shown in US dollars or tomans at a fixed sample rate.

## Built with

HTML, CSS, and JavaScript, with no framework and no build step.

## Run it

Open `index.html` in a browser, or serve the folder with any static server.

<img src="docs/mobile.jpg" alt="Mobile view" width="280">

## Note

This is an interactive front-end prototype. Names, prices, and contact details are sample data, and nothing is sent to a server.

## License

The code is available under the [MIT License](LICENSE). 

---

<div dir="rtl">

## نی‌نی‌کلاه؛ فروشگاه کلاه کودک

نمونه‌ی یک فروشگاه اینترنتی شاد: کلاه سه‌بعدی که می‌چرخد و رنگش عوض می‌شود، پیدا کردن سایز از روی دور سر، مجموعه‌ها، علاقه‌مندی و سبد خرید؛ فارسی و انگلیسی.

نمونه‌ی تعاملی رابط کاربری است؛ نام‌ها، قیمت‌ها و اطلاعات تماس فرضی هستند و چیزی به سرور فرستاده نمی‌شود.

</div>
