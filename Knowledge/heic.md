
# What is this file extension ?
A **.heic file** is a file format used to store images, which stands for **High Efficiency Image Container**.

It is a modern and highly efficient file format that uses advanced compression technology to deliver superior image quality at a smaller file size compared to older formats like JPEG.

### Key Features
- **Superior Compression:** The primary advantage of HEIC is its efficiency.3 It uses the **HEVC (High Efficiency Video Coding)** compression standard, which allows it to store images at a significantly smaller file size than a JPEG while maintaining the same or even better image quality.4 This is particularly useful for saving storage space on devices.    
- **Versatile Container:** The "Container" part of its name is important. A single HEIC file can hold more than just one image.6 It can store:    
    - **Multiple Photos:** A burst of photos taken in quick succession.
    - **Image Sequences:** Like those in an Apple "Live Photo" which includes a brief video clip.     
    - **Metadata:** Information such as image orientation, depth maps, and location data. 
### Common Usage and Compatibility

The HEIC format is most famously used as the **default photo format for Apple devices** (iPhones and iPads) since the release of **iOS 11**.9

While its use is growing, it can sometimes cause compatibility issues because not all operating systems or applications natively support HEIC files.10 Windows, for example, may require a codec pack to view them, and many web browsers still do not support them without conversion. Most devices will automatically convert HEIC files to JPEG when sharing them to ensure they can be opened on any platform.

# Compared to JPEG
HEIC is significantly better than JPEG in several key areas, primarily due to its more modern and efficient compression technology. The main advantage is its ability to deliver superior image quality at a much smaller file size.
### File Size and Compression

This is where HEIC excels the most. On average, a HEIC file is **50% smaller** than a comparable JPEG file while maintaining the same level of quality. This is because HEIC uses a more advanced compression algorithm called **HEVC (High Efficiency Video Coding)**, which can compress images more effectively with fewer noticeable artifacts. This saves a huge amount of storage space on devices and servers.
### Image Quality

Even at a smaller file size, HEIC often produces a better image. The compression is more intelligent, leading to smoother gradients and better-preserved details, especially in areas with complex textures or subtle color transitions. JPEG compression, on the other hand, can sometimes create blocky artifacts and introduce noise, which becomes more apparent with aggressive compression.
### Added Features

HEIC is not just a format for a single photo; it's a **container**. This allows it to hold multiple images and data in a single file, which JPEG cannot. For example:
- **Live Photos:** A single HEIC file can contain a burst of photos and a short video clip, creating the "Live Photo" effect on iPhones.    
- **Depth Maps:** HEIC can store depth information, allowing for sophisticated editing effects like changing the focus or background blur on a photo after it's taken.    

The main drawback of HEIC is its **compatibility**. While it is widely supported by modern Apple devices and recent versions of Windows, it may not be natively supported by all web browsers, older software, or various social media platforms, often requiring conversion to a JPEG.


# In Wordpress

WordPress ne prend pas en charge nativement les fichiers HEIC. Si vous essayez de télécharger un fichier `.heic` directement dans la bibliothèque de médias, vous obtiendrez un message d'erreur.

La meilleure et la plus simple des méthodes pour ajouter ce support est d'utiliser une extension (plugin) conçue pour cela. Ces extensions convertissent automatiquement vos fichiers `.heic` en un format compatible avec le web, comme le JPEG, au moment du téléversement.

### Solution recommandée : utiliser une extension
Cette méthode est la plus facile et ne requiert aucune connaissance en code.
1. **Installez une extension de conversion :**    
    - Dans votre tableau de bord WordPress, allez dans **Extensions → Ajouter**.        
    - Dans la barre de recherche, tapez **"HEIC"**.        
    - Vous trouverez plusieurs options. Une extension fiable et populaire est **"HEIC to JPEG"**.      
    - Cliquez sur **Installer maintenant** puis sur **Activer** une fois l'installation terminée.        
2. **Téléchargez vos images :**    
    - Une fois l'extension activée, il n'y a généralement pas de réglages complexes à faire.        
    - Vous pouvez maintenant téléverser vos fichiers `.heic` comme n'importe quelle autre image. L'extension détectera le format et les convertira automatiquement en JPEG.        
    - Le fichier JPEG converti sera stocké dans votre bibliothèque de médias, prêt à être utilisé sur votre site.      

### Autre méthode pour les utilisateurs avancés : le code

Si vous ne souhaitez pas installer d'extension, vous pouvez ajouter une petite fonction au fichier `functions.php` de votre thème. **Attention :** faites toujours une sauvegarde de ce fichier avant de le modifier, car une erreur de code peut rendre votre site inaccessible.
1. Accédez aux fichiers de votre thème (via un client FTP ou le gestionnaire de fichiers de votre hébergeur).    
2. Ouvrez le fichier `functions.php`.    
3. Ajoutez le code suivant à la fin du fichier :    

``` PHP
function add_heic_to_upload_mimes($mimes) {
    $mimes['heic'] = 'image/heic';
    return $mimes;
}
add_filter('upload_mimes', 'add_heic_to_upload_mimes');
```

**Attention :**
- Ce code permet à WordPress d'accepter le format `.heic`, mais **il ne le convertit pas**. L'image sera stockée, mais elle pourrait ne pas s'afficher correctement sur le site, car de nombreux navigateurs ne supportent pas encore nativement le format.    
- C'est pour cette raison que l'utilisation d'une extension de conversion est la solution la plus robuste et la plus pratique pour la plupart des utilisateurs.

## Not so simple
See [[HEIC support]].


# Search for more
- Togoda: https://togoda.com/search?query=heic
- Google: https://www.google.com/search?q=heic
- Google FR: https://www.google.fr/search?q=heic
- Yahoo Japan: https://search.yahoo.co.jp/search?p=heic
- Brave: https://search.brave.com/search?q=heic
- DuckDuckGo: https://duckduckgo.com/?q=heic
- Yandex: https://yandex.com/search/?text=heic
- Bing: https://www.bing.com/search?q=heic

- Reddit: https://www.reddit.com/search/?q=heic
- Quora: https://www.quora.com/search?q=heic
- Wikipedia: https://www.wikipedia.org/wiki/heic
- Internet Archive: https://archive.org/search?query=heic
- Anna's Archive: https://annas-archive.se/search?q=heic

[Ask AIs](https://tenbin.ai/workspace)
[Ask Perplexity](https://www.perplexity.ai/)
[Ask ChatGPT Search](https://chatgpt.com/?hints=search)
[Ask French SearXNG](https://searx.ox2.fr/search)  ([other SearXNG instances](https://searx.space/))

***
Nodes: 
***
Tags: 
