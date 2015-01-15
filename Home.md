jam:
init class:
{
stage1:{
  initHashTable:
  malloc hashtable and initVMlock

   registerStaticClassRef:
   store ref for class

   classlibInitialiseClass:
   1 get java_lang_VMClassLoaderData : find method: newLibraryUnloader data:hash table
   2 find java_lang_VMClassLoader:find createBootPackage
   3 find array_java_lang_Package
}
stage2: {
   initClass java_lang_Class:
   1 :  
}
}





