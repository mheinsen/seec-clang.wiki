These are the functions that we have modified to create SeeC mappings for LValue and RValue information. A list below a method shows the methods that it calls recursively (and are thus covered by the parent, if they are not called from another, non-modified location).

## Metadata format:

The metadata is stored on a global metadata named **"seec.clang.map"**. Each operand of this metadata is an MDNode with the following form:

**Mapping** = [ **Mapping Type**, **Statement Identifier**, **Mapped Value**, **Mapped Value** ]  

**Mapping Type** = **"lvalsimple"**, **"rvalscalar"**, or **"rvalaggregate"**.  

**Statement Identifier** = [ **File Identifier**, **Statement Index** ]

**File Identifier** = [ **File Name**, **Directory Name** ]

**Statement Index** = Integer index of the clang::Stmt in the ASTUnit.  

**Mapped Value** = **Mapped llvm::Argument**, **Mapped llvm::Instruction**, or **Mapped llvm::Value**.  

**Mapped llvm::Argument** = [ **"argument"**, **llvm::Function**, **Argument Number** ]  

**Mapped llvm::Instruction** = [ **"instruction"**, **llvm::Function**, **Instruction Index** ]  

**Mapped llvm::Value** = [ **"value"**, **llvm::Value** ]  

## LValue:
* CodeGenFunction::EmitLValue

## RValue:
* CodeGenFunction::EmitAnyExpr
* CGExprScalar.cpp: Value *Visit(Expr *E)
