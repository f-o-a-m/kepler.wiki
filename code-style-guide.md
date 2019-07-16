# data definitions with records
```hs
data Foo = Foo
  { fooCat :: Cat
  , fooDog :: Dog
  }
```
# data definitions with sum types
```hs
data Foo
  = Foo Bool String
  | Biz Int Word32
```

# data definitions with records in sum types
```hs
data Foo
  = Foo
      { fooDing :: Ding
      , fooDong :: Dong
      }
  | Biz
      { bizDing :: Ding
      , bizDong :: Dong
      }
```
# data definitions with product types
```hs
data Foo = Foo Bool Int

data Biz = Biz
  SomeLongNameOfType
  SomeLongNameOfType2
```

# constructors applied to records
```hs
Foo
  { fooCat = fooCat
  , fooDog = fooDog
  }
```
# where clauses
```hs
foo =
  f ...
  where
    f = ...
```

# let clauses
```hs
foo =
  let 
    f = ...
  in
    f ...
```
# function signatures
```hs
f :: Int -> Bool

ggggg ::
  ( Eq a
  , Show b
  , ShowFooBar b
  )
  => SomeLongNameOfType2
  -> SomeLongNameOfType2
  -> b
  -> a
  -> SomeLongNameOfType2

h
  :: SomeLongNameOfType2
  -> SomeLongNameOfType2
  -> b
  -> a
  -> SomeLongNameOfType2
```

# class instances

```hs
instance SomeClass Foo where singleFunction = genericSomeClass

instance OtherClass Foo where
  otherFunctionWithNonGenericDefinition = ....
```