Empty elements are created as siblings to a parent of the display names on posts and user cards.

Use a userstyle manager such as 
[Stylus](https://github.com/openstyles/stylus) 
([Chrome](https://chromewebstore.google.com/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne)/[Firefox](https://addons.mozilla.org/en-US/firefox/addon/styl-us/))
to add a style that utilizes these classes.

---

Example:
```css
.xp-user-mutual + div span span {
    color: #1d9bf0;
}

.xp-user-followed + div span span {
    color: #1df0db;
}

.xp-user-follower + div span span {
    color: #f0711d;
}
```
Preview of user cards:

![image](https://github.com/reino08/XPlus/assets/170168346/fa4b85a9-0efb-496b-89c9-ba5dfdba5795)
