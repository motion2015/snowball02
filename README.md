1. 깃 연결

```bash
echo "# snowball02" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/motion2015/snowball02.git
git push -u origin main

```

2. SCSS : @for

```scss
@for $i from 1 through 5 {
  &:nth-child(#{$i}) {
    a {
      &::before {
        background: url('../images/quick_icon' + $i + '.png')
          no-repeat
          0
          0 /
          100%
          auto;
        //dbackground-size: cover;
      }
    }
  }
}
```

3. background-positon -> transition

```scss
&:hover {
  a {
    background-color: $blue1f;
    border-radius: 0 0 50% 0;
    color: $white;
    &::before {
      background-position: 0 bottom !important;
    }
  }
}

a {
  &::before {
    content: '';
    display: block;
    width: 80px;
    height: 80px;
    transition: 0.3s;
  }
}
```
