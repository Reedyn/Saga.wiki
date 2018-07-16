Since I don't have any intention of putting in hacks into the theme anymore I've created the feature displaying a gallery as an addon here.

# How To Install and Use
Use the code below to install the gallery addon

## Code Injection

### Blog Header
```html
<style>
section.gallery {
  display: flex;
  flex-wrap: wrap;
}
section.gallery::after {
  content: '';
  flex-grow: 999999999;
    min-width: 20%;
}
section.gallery figure {
  margin: 5px;
  position: relative;
}
i{
  display: block;
}
section.gallery figure img {
  position: absolute;
  top: 0;
  width: 100%;
  vertical-align: bottom;
  margin: 0 !important;
}
    
    @media screen and (min-width: 800px) {
    section.gallery {
        max-width: 120%;
        width: 120%;
        margin-left: calc(-10% - 5px);
        margin-top: 40px;
        margin-bottom: 40px
    }
}
@media screen and (min-width: 1400px) {
    section.gallery {
        max-width: 200%;
        width: 200%;
        margin-left: calc(-50% - 5px)
    }
}
</style>
```

### Blog Footer
```html
<script>
window.addEventListener("load", () => {

    const setHeight = function () {
        if(window.innerWidth > 400 && window.innerWidth < 1200){
            return window.innerWidth / 4;
        } else if (window.innerWidth >= 1200) {
            return 500;
        } else {
            return 100;
        }

    }
    const height = setHeight();
    document.querySelector('#gallery').setAttribute('data-height',height);
    document.querySelectorAll('#gallery figure').forEach((element) => {
        const image = element.querySelector('img');
        const paddingBottom = image.naturalHeight/image.naturalWidth*100+'%'
        const containerStyling = 'width:'+image.naturalWidth*height/image.naturalHeight+'px;flex-grow:'+image.naturalWidth*200/image.naturalHeight
        element.setAttribute('style',containerStyling)
        let i = document.createElement('i');
        i.setAttribute('style','padding-bottom:'+image.naturalHeight/image.naturalWidth*100+'%')
        element.appendChild(i)
    })
});
</script>
```

## In the content

```html
<section class="gallery" id="gallery">
    <figure><img src="IMGURL" alt=""></figure>
</section>
```