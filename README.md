# ১৫টি ছবির নামের একটি তালিকা
image_names = [
    "photo_01.jpg",
    "landscape_sunset.png",
    "portrait_model.webp",
    "abstract_art.jpeg",
    "wildlife_lion.tiff",
    "food_dish.jpg",
    "architecture_building.png",
    "event_wedding.jpeg",
    "travel_beach.webp",
    "still_life_vase.jpg",
    "cityscape_night.png",
    "macro_flower.jpeg",
    "sports_action.webp",
    "historical_document.jpg",
    "graphic_design.png"
]

# প্রতিটি ছবির নাম প্রিন্ট করা
print("এখানে ১৫টি ছবির নাম এবং তাদের ফাইল এক্সটেনশন দেওয়া হলো:")
print("-" * 45) # একটি বিভাজক রেখা
for i, name in enumerate(image_names):
    # i+1 দিয়ে ছবির ক্রমিক সংখ্যা দেখানো হচ্ছে
    print(f"ছবি {i+1}: {name}")

print("-" * 45)
print(f"মোট ছবির সংখ্যা: {len(image_names)}")
