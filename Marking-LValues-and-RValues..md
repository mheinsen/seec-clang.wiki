These are the functions that we have modified to create SeeC mappings for LValue and RValue information. A list below a method shows the methods that it calls recursively (and are thus covered by the parent, if they are not called from another, non-modified location).

## LValue:
CodeGenFunction::EmitLValue

## RValue:
CodeGenFunction::EmitAnyExpr
* RValue::get(EmitScalarExpr())
* RValue::getComplex(EmitComplexExpr())
* EmitAggExpr().asRValue()

CodeGenFunction::EmitLoadOfLValue
* ...