### Justification
Processing provides a number of convenience methods, not all of which can be readily implemented in ruby-processing. Some of these methods were provided in ruby-processing using a hack to make class methods available as instance methods, this is unsatisfactory, but also unecessary where good alternatives exist using ruby. The ruby-processing-2.5.1 does not remove these methods (but this is likekly to happen on the next release ruby-processing-2.6.0). 
### Methods being deprecated
pow, second, minute, hour, day, month, year, sq,  degrees, radians, mag, println, hex, abs, binary, ceil, nf, nfc, nfp, nfs, round, trim, unbinary, unhex
## Alternatives
1. `pow(a, b)` use `a**b` (ruby methods have always been preffered)
2. `day` use `t = Time.now` and `t.day` (avoid magic methods)
3. `hour` use `t = Time.now` and `t.hour` (avoid magic methods)
4. `minute` use `t = Time.now` and `t.min` (avoid magic methods)
5. `second` use `t = Time.now` and `t.sec` (avoid magic methods)
6. `year` use `t = Time.now` and `t.year` (avoid magic methods)
7. `sq(a)` prefer `a * a` avoid pointless convenience methods 
8. `degrees(theta)` prefer `theta.degrees` (in ruby everything is an object)
9. `radians(theta)` prefer `theta.radians` (in ruby everything is an object)
10. `hex(string)` prefer `string.hex` (a regular ruby method)
11. `println(val)` prefer `puts val`
12. `abs(val)` prefer `val.abs` (in ruby everything is an object)
13. `round(val)` prefer `val.round` (in ruby everything is an object)
14. `ceil(val)` prefer `val.ceil` (in ruby everything is an object)

etc....
nf, nfp, nfs, nfp formatting methods are all readily replace in ruby.
