This document draws from [Apple's documentation](https://developer.apple.com/documentation/objectivec/objective-c_runtime?language=objc) and an [example program I found](https://gist.github.com/mikeash/7603035) that uses the runtime API extensively, but still falls back on Objective-C built-in facilities for certain things.

# Classes

An empty class (to which we can dynamically add things to) can be created dynamically using the `objc_allocateClassPair` function. This function requires a superclass argument. `NSObject` can be used. The class can be looked up with the `objc_lookUpClass` function.

In the Lisp library, `*ns-object*` is bound to the `NSObject` class.

    (defvar *my-class* (objc-alloc-class-pair *ns-object* "MadeWithLisp" 0))

### Caution

This C function can fail, in which case it will return a NULL pointer.

The third argument is documented as being "The number of bytes to allocate for indexed ivars at the end of the class and metaclass objects." I'm not sure what an "indexed" ivar is. An ivar is an instance variable.

## Getting the class of an object

    (object-get-class *my-class*)

Classes have metaclasses. 

## Adding instance variables to a class.

`class_addIvar` can be used for this purpose.

    class_addIvar(_class, "firstName", sizeof(id), log2(sizeof(id)), @encode(id));

Or in Lisp:

    (add-ivar *my-class* "firstName" :pointer :id)
    (add-ivar *my-class* "lastName" :pointer :id)
    (add-ivar *my-class* "age" :int :int)
    ;; Signals an error if the underlying C function
    ;; returns an error code. The C API provides no
    ;; diagnostics of any kind.

Ivars are Objective-C objects. The list of ivars associated with a class can be generated
like this:

    (get-ivars *my-class*)

These objects have a class, but calling `class-getname` on this class results in a NULL pointer.

# Methods

Similar to CLOS, methods are objects that carry metadata, including a function to implement the method's behavior.

In Objective-C, creating a method looks like this:

    class_addMethod(_class, @selector(initWithFirstName:lastName:age:), initIMP, initTypes);

The `@selector` notation creates a `SEL` object, which is an opaque object. 

There is, however, a function named `sel_registerName` that can dynamically construct a selector.

## Setting instance variables

The procedure for setting an instance variable differs depending on whether
the value is a pointer or not. 

### Pointers

    (object-set-ivar *my-object* (class-get-instance-variable *my-class* "variableName")
                     value)

### Non-pointers

It is necessary to adapt some C code in this case:

```
        ptrdiff_t ageOffset = ivar_getOffset(class_getInstanceVariable(c, "age"));
        
        void setAge(int age) {
            char *agePtr = ((char *)self) + ageOffset;
            int *agePtr_i = (int*)agePtr;
            *agePtr_i = age;
        }
```

Or in Lisp:

```
    (defvar *age-offset* (ivar-get-offset (class-get-instance-variable *my-class* "age")))

    (defimp set-my-class-age ((value :int))
      (setf (mem-ref self :int *age-offset*) value)

```

The implementation function can be created in Lisp using the `defimp` macro:

    (defimp test-class-init ((first-name :string) (last-name :string) (age :int))
        (setf (objc-slot-value self "firstName")
              (foreign-string-alloc first-name))
        (setf (objc-slot-value self "lastName")
              (foreign-string-alloc last-name))
        (setf (mem-ref self :int (ivar-get-offset (class-get-instance-variable *my-class* "age")))
                       age)
        self)

 Here's an attempt at creating the method:

    (class-add-method *my-class* (sel-register-name "initWithFirstName:lastName:age:")
                      (callback test-class-init)
                      (apply #'concatenate 'string
			      (mapcar #'encode-type
				      '(:id :id :sel :id :id :uint))))


Due to the use of `cffi:foreign-string-alloc`, it's necessary to override this object's `dalloc`
method:

    (defimp my-class-dealloc ()
      (foreign-string-free (objc-slot-value self "firstName"))
      (foreign-string-free (objc-slot-value self "lastName"))
      (%send self (method-getname
                    (get-method-by-name self "dealloc"))
                  :void nil :super t))

    (class-add-method *my-class* (sel-register-name "dealloc")
                      (callback test-class-init)
                      (apply #'concatenate 'string
			      (mapcar #'encode-type
				      '(:id :id :sel :id :id :uint))))


It's evident that this worked, because I can see the method in the list returned by this:

    (get-direct-methods *my-class*)

I am not sure why the type string at the end begins with encodings for
`(:id :id :sel). This was copied from the [example program](https://gist.github.com/mikeash/7603035) without understanding it.

These three types appear to be a list of:

* The method's return type
* The type of `self`
* The type `:sel` as pure boilerplate.

The following types are the types of the parameters.

Accessing the data in a class can only be accomplished by additional methods, so I'll add one to get the `firstName`:

    (defimp test-class-first-name ()
      (objc-slot-value self "firstName"))
    
    (class-add-method *my-class* (sel-register-name "firstName")
                      (callback test-class-first-name)
                      (apply #'concatenate 'string
			      (mapcar #'encode-type
				      '(:string :id :sel))))

This is based on the badly-named `objc_getIvar`. It apparently only works for instance
variables with pointer types. In the example program, this is how an integer getter is
implemented:

```
        ptrdiff_t ageOffset = ivar_getOffset(class_getInstanceVariable(c, "age"));

        IMP ageIMP = imp_implementationWithBlock(^(id self) {
            char *agePtr = ((char *)(__bridge void *)self) + ageOffset;
            NSUInteger age;
            memcpy(&age, agePtr, sizeof(age));
            return age;
        });
```

What's happening here is obscured by the double cast: The integer value has to be copied
from some offset (in bytes) from the address of `self`. It probably could have been
written more simply as:

```
        ptrdiff_t ageOffset = ivar_getOffset(class_getInstanceVariable(c, "age"));

        IMP ageIMP = imp_implementationWithBlock(^(id self) {
            char *agePtr = ((char *)self) + ageOffset;
            return *((NSUInteger*)agePtr);
        });
```

In Lisp I can do this:

    (ivar-get-offset (class-get-instance-variable *my-class* "age"))

This yields the value `24`. Then I write this accessor:

    (defimp my-class-age ()
      (mem-ref self :int 24))

    (class-add-method *my-class* (sel-register-name "age")
                      (callback my-class-age)
                      (apply #'concatenate 'string
			      (mapcar #'encode-type
				      '(:int :id :sel))))

After the methods are all created, it is necessary to register the class:

    (objc-register-class-pair *my-class*)

After this, the class can no longer be modified. Now we're ready to make instances. But the example
program relies on the Objective-C compiler to generate the code to do this.

In Lisp, I have developed the function `%send`, which sends an Objective-C message to an object.
To use it, you need a pointer to the Objective-C `SEL` object for the method. We need the `alloc`
selector in order to create an object. 

This selector is part of the `*my-class*` class's metaclass. The method containing the selector can
be gotten like this:

    (defvar *meth* (get-method-by-name (object-get-class *my-class*) "alloc"))

The selector can be obtained using another poorly-named Objective-C function:

    (method-getname meth)

Now that I have the selector, it is finally possible to allocate an object:

    (%send *my-class* *alloc-selector* :pointer nil)

Or more all in one step:

    (defparameter *my-object*
      (%send *my-class* (method-getname 
                          (get-method-by-name (object-get-class *my-class*) "alloc")) :pointer nil))

Incidentally, the above crashes the process if the call to `objc-register-class-pair` is forgotten.

There is also a `methods-matching-regex`, because fuck memorizing Objective-C's interminable
selector names and trying to reconstruct them from documentation or Objective-C source code,
where they're presented differently.

The object can be initialized like this:

```
OBJ-CFFI> (%send *my-object* (method-getname (get-method-by-name (object-get-class *my-object*) "initWithFirstName:lastName:age:"))
		 :pointer 
		 (:string "John"
		  :string "Doe" 
		  :int 42))
#.(SB-SYS:INT-SAP #X019007C0)
OBJ-CFFI> *my-object*
#.(SB-SYS:INT-SAP #X019007C0)
```

You can see that the call returned `*my-object*` itself, just like it was supposed to.

You can directly inspect all of the ivars of the object using the `objc-slot-value` function:

```
(foreign-string-to-lisp (objc-slot-value *my-object* "firstName"))
"John"
4
OBJ-CFFI> (foreign-string-to-lisp (objc-slot-value *my-object* "lastName"))
"Doe"
3
OBJ-CFFI> (objc-slot-value *my-object* "age" :by-offset t)
42
OBJ-CFFI> (objc-slot-value *my-object* "age")
#.(SB-SYS:INT-SAP #X0000002A)

```

That last result casts some doubt on whether it was really necessary to implement all the ivar-offset
bullshit. Perhaps it's possible to store structs by value in ivars. That's the only use-case I can
think of for this functionality.

Now to test the accessors:

```
OBJ-CFFI> (%send *my-object* (method-getname
			      (get-method-by-name (object-get-class *my-object*)
						  "firstName"))
		 :string
		 nil)
"John"
OBJ-CFFI> (%send *my-object* (method-getname
			      (get-method-by-name (object-get-class *my-object*)
						  "age"))
		 :int
		 nil)
; The value
;   42
; is not of type
;   SB-SYS:SYSTEM-AREA-POINTER
; when binding SB-ALIEN::VALUE
;    [Condition of type TYPE-ERROR]

```

Almost there. The problem is that in the `defimp` macro I assumed that all `IMP` functions would return pointers,
but the `age` accessor returns an integer.