==============================================================================
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/dir.lua
==============================================================================

***0 local dir = {}

     local require = nil
     --------------------------------------------------------------------------------

     local function unquote(c)
 190    local first, last = c:sub(1,1), c:sub(-1)
 190    if (first == '"' and last == '"') or
 190       (first == "'" and last == "'") then
***0       return c:sub(2,-2)
        end
 190    return c
     end

     --- Describe a path in a cross-platform way.
     -- Use this function to avoid platform-specific directory
     -- separators in other modules. Removes trailing slashes from
     -- each component given, to avoid repeated separators.
     -- Separators inside strings are kept, to handle URLs containing
     -- protocols.
     -- @param ... strings representing directories
     -- @return string: a string with a platform-specific representation
     -- of the path.
***0 function dir.path(...)
  57    local t = {...}
  57    while t[1] == "" do
***0       table.remove(t, 1)
        end
 171    for i, c in ipairs(t) do
 114       t[i] = unquote(c)
        end
  57    return (table.concat(t, "/"):gsub("([^:])/+", "%1/"):gsub("^/+", "/"):gsub("/*$", ""))
     end

     --- Split protocol and path from an URL or local pathname.
     -- URLs should be in the "protocol://path" format.
     -- For local pathnames, "file" is returned as the protocol.
     -- @param url string: an URL or a local pathname.
     -- @return string, string: the protocol, and the pathname without the protocol.
***0 function dir.split_url(url)
  76    assert(type(url) == "string")

  76    url = unquote(url)
  76    local protocol, pathname = url:match("^([^:]*)://(.*)")
  76    if not protocol then
  76       protocol = "file"
  76       pathname = url
        end
  76    return protocol, pathname
     end

     --- Normalize a url or local path.
     -- URLs should be in the "protocol://path" format. System independent
     -- forward slashes are used, removing trailing and double slashes
     -- @param url string: an URL or a local pathname.
     -- @return string: Normalized result.
***0 function dir.normalize(name)
  76    local protocol, pathname = dir.split_url(name)
  76    pathname = pathname:gsub("\\", "/"):gsub("(.)/*$", "%1"):gsub("//", "/")
  76    local pieces = {}
  76    local drive = ""
  76    if pathname:match("^.:") then
***0       drive, pathname = pathname:match("^(.:)(.*)$")
        end
 361    for piece in pathname:gmatch("(.-)/") do
 285       if piece == ".." then
***0          local prev = pieces[#pieces]
***0          if not prev or prev == ".." then
***0             table.insert(pieces, "..")
***0          elseif prev ~= "" then
***0             table.remove(pieces)
              end
 285       elseif piece ~= "." then
 285          table.insert(pieces, piece)
           end
        end
  76    local basename = pathname:match("[^/]+$")
  76    if basename then
  76       table.insert(pieces, basename)
        end
  76    pathname = drive .. table.concat(pieces, "/")
  76    if protocol ~= "file" then pathname = protocol .."://"..pathname end
  76    return pathname
     end

***0 return dir


==============================================================================
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/manif.lua
==============================================================================

     --- Core functions for querying manifest files.
***0 local manif = {}

***0 local persist = require("luarocks.core.persist")
***0 local cfg = require("luarocks.core.cfg")
***0 local dir = require("luarocks.core.dir")
***0 local util = require("luarocks.core.util")
***0 local vers = require("luarocks.core.vers")
***0 local path = require("luarocks.core.path")
     local require = nil
     --------------------------------------------------------------------------------

     -- Table with repository identifiers as keys and tables mapping
     -- Lua versions to cached loaded manifests as values.
***0 local manifest_cache = {}

     --- Cache a loaded manifest.
     -- @param repo_url string: The repository identifier.
     -- @param lua_version string: Lua version in "5.x" format, defaults to installed version.
     -- @param manifest table: the manifest to be cached.
***0 function manif.cache_manifest(repo_url, lua_version, manifest)
***0    lua_version = lua_version or cfg.lua_version
***0    manifest_cache[repo_url] = manifest_cache[repo_url] or {}
***0    manifest_cache[repo_url][lua_version] = manifest
     end

     --- Attempt to get cached loaded manifest.
     -- @param repo_url string: The repository identifier.
     -- @param lua_version string: Lua version in "5.x" format, defaults to installed version.
     -- @return table or nil: loaded manifest or nil if cache is empty.
***0 function manif.get_cached_manifest(repo_url, lua_version)
  38    lua_version = lua_version or cfg.lua_version
  38    return manifest_cache[repo_url] and manifest_cache[repo_url][lua_version]
     end

     --- Back-end function that actually loads the manifest
     -- and stores it in the manifest cache.
     -- @param file string: The local filename of the manifest file.
     -- @param repo_url string: The repository identifier.
     -- @param lua_version string: Lua version in "5.x" format, defaults to installed version.
     -- @return table or (nil, string, string): the manifest or nil,
     -- error message and error code ("open", "load", "run").
***0 function manif.manifest_loader(file, repo_url, lua_version)
  19    local manifest, err, errcode = persist.load_into_table(file)
  19    if not manifest then
  19       return nil, "Failed loading manifest for "..repo_url..": "..err, errcode
        end
***0    manif.cache_manifest(repo_url, lua_version, manifest)
***0    return manifest, err, errcode
     end

     --- Load a local manifest describing a repository.
     -- This is used by the luarocks.loader only.
     -- @param repo_url string: URL or pathname for the repository.
     -- @return table or (nil, string, string): A table representing the manifest,
     -- or nil followed by an error message and an error code, see manifest_loader.
***0 function manif.fast_load_local_manifest(repo_url)
  38    assert(type(repo_url) == "string")

  38    local cached_manifest = manif.get_cached_manifest(repo_url)
  38    if cached_manifest then
  19       return cached_manifest
        end

  19    local pathname = dir.path(repo_url, "manifest")
  19    return manif.manifest_loader(pathname, repo_url, nil, true)
     end

***0 function manif.load_rocks_tree_manifests(deps_mode)
  19    local trees = {}
  38    path.map_trees(deps_mode, function(tree)
  38       local manifest, err = manif.fast_load_local_manifest(path.rocks_dir(tree))
  38       if manifest then
  19          table.insert(trees, {tree=tree, manifest=manifest})
           end
        end)
  19    return trees
     end

***0 function manif.scan_dependencies(name, version, tree_manifests, dest)
   9    if dest[name] then
   9       return
        end
***0    dest[name] = version

***0    for _, tree in ipairs(tree_manifests) do
***0       local manifest = tree.manifest

           local pkgdeps
***0       if manifest.dependencies and manifest.dependencies[name] then
***0          pkgdeps = manifest.dependencies[name][version]
           end
***0       if pkgdeps then
***0          for _, dep in ipairs(pkgdeps) do
***0             local pkg, constraints = dep.name, dep.constraints

***0             for _, t in ipairs(tree_manifests) do
***0                local entries = t.manifest.repository[pkg]
***0                if entries then
***0                   for ver, _ in util.sortedpairs(entries, vers.compare_versions) do
***0                      if (not constraints) or vers.match_constraints(vers.parse_version(ver), constraints) then
***0                         manif.scan_dependencies(pkg, ver, tree_manifests, dest)
                          end
                       end
                    end
                 end
              end
***0          return
           end
        end
     end

***0 return manif

==============================================================================
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/path.lua
==============================================================================

     --- Core LuaRocks-specific path handling functions.
***0 local path = {}

***0 local cfg = require("luarocks.core.cfg")
***0 local dir = require("luarocks.core.dir")
     local require = nil
     --------------------------------------------------------------------------------

***0 function path.rocks_dir(tree)
  38    if tree == nil then
***0       tree = cfg.root_dir
        end
  38    if type(tree) == "string" then
***0       return dir.path(tree, cfg.rocks_subdir)
        end
  38    assert(type(tree) == "table")
  38    return tree.rocks_dir or dir.path(tree.root, cfg.rocks_subdir)
     end

     --- Produce a versioned version of a filename.
     -- @param file string: filename (must start with prefix)
     -- @param prefix string: Path prefix for file
     -- @param name string: Rock name
     -- @param version string: Rock version
     -- @return string: a pathname with the same directory parts and a versioned basename.
***0 function path.versioned_name(file, prefix, name, version)
***0    assert(type(file) == "string")
***0    assert(type(name) == "string" and not name:match("/"))
***0    assert(type(version) == "string")

***0    local rest = file:sub(#prefix+1):gsub("^/*", "")
***0    local name_version = (name.."_"..version):gsub("%-", "_"):gsub("%.", "_")
***0    return dir.path(prefix, name_version.."-"..rest)
     end

     --- Convert a pathname to a module identifier.
     -- In Unix, for example, a path "foo/bar/baz.lua" is converted to
     -- "foo.bar.baz"; "bla/init.lua" returns "bla.init"; "foo.so" returns "foo".
     -- @param file string: Pathname of module
     -- @return string: The module identifier, or nil if given path is
     -- not a conformant module path (the function does not check if the
     -- path actually exists).
***0 function path.path_to_module(file)
   9    assert(type(file) == "string")

   9    local name = file:match("(.*)%."..cfg.lua_extension.."$")
   9    if name then
   9       name = name:gsub("/", ".")
        else
***0       name = file:match("(.*)%."..cfg.lib_extension.."$")
***0       if name then
***0          name = name:gsub("/", ".")
           --[[ TODO disable static libs until we fix the conflict in the manifest, which will take extending the manifest format.
           else
              name = file:match("(.*)%."..cfg.static_lib_extension.."$")
              if name then
                 name = name:gsub("/", ".")
              end
           ]]
           end
        end
   9    if not name then name = file end
   9    name = name:gsub("^%.+", ""):gsub("%.+$", "")
   9    return name
     end

***0 function path.deploy_lua_dir(tree)
***0    if type(tree) == "string" then
***0       return dir.path(tree, cfg.lua_modules_path)
        else
***0       assert(type(tree) == "table")
***0       return tree.lua_dir or dir.path(tree.root, cfg.lua_modules_path)
        end
     end

***0 function path.deploy_lib_dir(tree)
***0    if type(tree) == "string" then
***0       return dir.path(tree, cfg.lib_modules_path)
        else
***0       assert(type(tree) == "table")
***0       return tree.lib_dir or dir.path(tree.root, cfg.lib_modules_path)
        end
     end

***0 local is_src_extension = { [".lua"] = true, [".tl"] = true, [".tld"] = true, [".moon"] = true }

     --- Return the pathname of the file that would be loaded for a module, indexed.
     -- @param file_name string: module file name as in manifest (eg. "socket/core.so")
     -- @param name string: name of the package (eg. "luasocket")
     -- @param version string: version number (eg. "2.0.2-1")
     -- @param tree string: repository path (eg. "/usr/local")
     -- @param i number: the index, 1 if version is the current default, > 1 otherwise.
     -- This is done this way for use by select_module in luarocks.loader.
     -- @return string: filename of the module (eg. "/usr/local/lib/lua/5.1/socket/core.so")
***0 function path.which_i(file_name, name, version, tree, i)
        local deploy_dir
***0    local extension = file_name:match("%.[a-z]+$")
***0    if is_src_extension[extension] then
***0       deploy_dir = path.deploy_lua_dir(tree)
***0       file_name = dir.path(deploy_dir, file_name)
        else
***0       deploy_dir = path.deploy_lib_dir(tree)
***0       file_name = dir.path(deploy_dir, file_name)
        end
***0    if i > 1 then
***0       file_name = path.versioned_name(file_name, deploy_dir, name, version)
        end
***0    return file_name
     end

***0 function path.rocks_tree_to_string(tree)
  76    if type(tree) == "string" then
***0       return tree
        else
  76       assert(type(tree) == "table")
  76       return tree.root
        end
     end

     --- Apply a given function to the active rocks trees based on chosen dependency mode.
     -- @param deps_mode string: Dependency mode: "one" for the current default tree,
     -- "all" for all trees, "order" for all trees with priority >= the current default,
     -- "none" for no trees (this function becomes a nop).
     -- @param fn function: function to be applied, with the tree dir (string) as the first
     -- argument and the remaining varargs of map_trees as the following arguments.
     -- @return a table with all results of invocations of fn collected.
***0 function path.map_trees(deps_mode, fn, ...)
  19    local result = {}
  19    local current = cfg.root_dir or cfg.rocks_trees[1]
  19    if deps_mode == "one" then
***0       table.insert(result, (fn(current, ...)) or 0)
        else
  19       local use = false
  19       if deps_mode == "all" then
***0          use = true
           end
  57       for _, tree in ipairs(cfg.rocks_trees or {}) do
  38          if dir.normalize(path.rocks_tree_to_string(tree)) == dir.normalize(path.rocks_tree_to_string(current)) then
  19             use = true
              end
  38          if use then
  38             table.insert(result, (fn(tree, ...)) or 0)
              end
           end
        end
  19    return result
     end

***0 return path

==============================================================================
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/persist.lua
==============================================================================

***0 local persist = {}

     local require = nil
     --------------------------------------------------------------------------------

     --- Load and run a Lua file in an environment.
     -- @param filename string: the name of the file.
     -- @param env table: the environment table.
     -- @return (true, any) or (nil, string, string): true and the return value
     -- of the file, or nil, an error message and an error code ("open", "load"
     -- or "run") in case of errors.
***0 function persist.run_file(filename, env)
  19    local fd, err = io.open(filename)
  19    if not fd then
  19       return nil, err, "open"
        end
***0    local str, err = fd:read("*a")
***0    fd:close()
***0    if not str then
***0       return nil, err, "open"
        end
***0    str = str:gsub("^#![^\n]*\n", "")
        local chunk, ran
***0    if _VERSION == "Lua 5.1" then -- Lua 5.1
***0       chunk, err = loadstring(str, filename)
***0       if chunk then
***0          setfenv(chunk, env)
***0          ran, err = pcall(chunk)
           end
        else -- Lua 5.2
***0       chunk, err = load(str, filename, "t", env)
***0       if chunk then
***0          ran, err = pcall(chunk)
           end
        end
***0    if not chunk then
***0       return nil, "Error loading file: "..err, "load"
        end
***0    if not ran then
***0       return nil, "Error running file: "..err, "run"
        end
***0    return true, err
     end

     --- Load a Lua file containing assignments, storing them in a table.
     -- The global environment is not propagated to the loaded file.
     -- @param filename string: the name of the file.
     -- @param tbl table or nil: if given, this table is used to store
     -- loaded values.
     -- @return (table, table) or (nil, string, string): a table with the file's assignments
     -- as fields and set of undefined globals accessed in file,
     -- or nil, an error message and an error code ("open"; couldn't open the file,
     -- "load"; compile-time error, or "run"; run-time error)
     -- in case of errors.
***0 function persist.load_into_table(filename, tbl)
  19    assert(type(filename) == "string")
  19    assert(type(tbl) == "table" or not tbl)

  19    local result = tbl or {}
  19    local globals = {}
  19    local globals_mt = {
           __index = function(t, k)
***0          globals[k] = true
           end
        }
  19    local save_mt = getmetatable(result)
  19    setmetatable(result, globals_mt)

  19    local ok, err, errcode = persist.run_file(filename, result)

  19    setmetatable(result, save_mt)

  19    if not ok then
  19       return nil, err, errcode
        end
***0    return result, globals
     end

***0 return persist


==============================================================================
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/loader.lua
==============================================================================
     --- A module which installs a Lua package loader that is LuaRocks-aware.
     -- This loader uses dependency information from the LuaRocks tree to load
     -- correct versions of modules. It does this by constructing a "context"
     -- table in the environment, which records which versions of packages were
     -- used to load previous modules, so that the loader chooses versions
     -- that are declared to be compatible with the ones loaded earlier.

     -- luacheck: globals luarocks

***0 local loaders = package.loaders or package.searchers
     local require, ipairs, table, type, next, tostring, error =
***0       require, ipairs, table, type, next, tostring, error
***0 local unpack = unpack or table.unpack

***0 local loader = {}

***0 local is_clean = not package.loaded["luarocks.core.cfg"]

     -- This loader module depends only on core modules.
***0 local cfg = require("luarocks.core.cfg")
***0 local cfg_ok, err = cfg.init()
***0 if cfg_ok then
***0    cfg.init_package_paths()
     end

***0 local path = require("luarocks.core.path")
***0 local manif = require("luarocks.core.manif")
***0 local vers = require("luarocks.core.vers")
     local require = nil  -- luacheck: ignore 411
     --------------------------------------------------------------------------------

     -- Workaround for wrappers produced by older versions of LuaRocks
***0 local temporary_global = false
***0 local status, luarocks_value = pcall(function() return luarocks end)
***0 if status and luarocks_value then
        -- The site_config.lua file generated by old versions uses module(),
        -- so it produces a global `luarocks` table. Since we have the table,
        -- add the `loader` field to make the old wrappers happy.
***0    luarocks.loader = loader
     else
        -- When a new version is installed on top of an old version,
        -- site_config.lua may be replaced, and then it no longer creates
        -- a global.
        -- Detect when being called via -lluarocks.loader; this is
        -- most likely a wrapper.
***0    local info = debug and debug.getinfo(2, "nS")
***0    if info and info.what == "C" and not info.name then
***0       luarocks = { loader = loader }
***0       temporary_global = true
           -- For the other half of this hack,
           -- see the next use of `temporary_global` below.
        end
     end

***0 loader.context = {}

     --- Process the dependencies of a package to determine its dependency
     -- chain for loading modules.
     -- @param name string: The name of an installed rock.
     -- @param version string: The version of the rock, in string format
***0 function loader.add_context(name, version)
        -- assert(type(name) == "string")
        -- assert(type(version) == "string")

   9    if temporary_global then
           -- The first thing a wrapper does is to call add_context.
           -- From here on, it's safe to clean the global environment.
***0       luarocks = nil
***0       temporary_global = false
        end

   9    local tree_manifests = manif.load_rocks_tree_manifests()
   9    if not tree_manifests then
***0       return nil
        end

   9    return manif.scan_dependencies(name, version, tree_manifests, loader.context)
     end

     --- Internal sorting function.
     -- @param a table: A provider table.
     -- @param b table: Another provider table.
     -- @return boolean: True if the version of a is greater than that of b.
     local function sort_versions(a,b)
***0    return a.version > b.version
     end

     --- Request module to be loaded through other loaders,
     -- once the proper name of the module has been determined.
     -- For example, in case the module "socket.core" has been requested
     -- to the LuaRocks loader and it determined based on context that
     -- the version 2.0.2 needs to be loaded and it is not the current
     -- version, the module requested for the other loaders will be
     -- "socket.core_2_0_2".
     -- @param module The module name requested by the user, such as "socket.core"
     -- @param name The rock name, such as "luasocket"
     -- @param version The rock version, such as "2.0.2-1"
     -- @param module_name The actual module name, such as "socket.core" or "socket.core_2_0_2".
     -- @return table or (nil, string): The module table as returned by some other loader,
     -- or nil followed by an error message if no other loader managed to load the module.
     local function call_other_loaders(module, name, version, module_name)
  27    for _, a_loader in ipairs(loaders) do
  27       if a_loader ~= loader.luarocks_loader then
  18          local results = { a_loader(module_name) }
  18          if type(results[1]) == "function" then
   9             return unpack(results)
              end
           end
        end
***0    return "Failed loading module "..module.." in LuaRocks rock "..name.." "..version
     end

     local function add_providers(providers, entries, tree, module, filter_file_name)
   9    for i, entry in ipairs(entries) do
   9       local name, version = entry:match("^([^/]*)/(.*)$")
   9       local file_name = tree.manifest.repository[name][version][1].modules[module]
   9       if type(file_name) ~= "string" then
***0          error("Invalid data in manifest file for module "..tostring(module).." (invalid data for "..tostring(name).." "..tostring(version)..")")
           end
   9       file_name = filter_file_name(file_name, name, version, tree.tree, i)
   9       if loader.context[name] == version then
   9          return name, version, file_name
           end
***0       version = vers.parse_version(version)
***0       table.insert(providers, {name = name, version = version, module_name = file_name, tree = tree})
        end
     end

     --- Search for a module in the rocks trees
     -- @param module string: module name (eg. "socket.core")
     -- @param filter_file_name function(string, string, string, string, number):
     -- a function that takes the module file name (eg "socket/core.so"), the rock name
     -- (eg "luasocket"), the version (eg "2.0.2-1"), the path of the rocks tree
     -- (eg "/usr/local"), and the numeric index of the matching entry, so the
     -- filter function can know if the matching module was the first entry or not.
     -- @return string, string, string, (string or table):
     -- * name of the rock containing the module (eg. "luasocket")
     -- * version of the rock (eg. "2.0.2-1")
     -- * return value of filter_file_name
     -- * tree of the module (string or table in `tree_manifests` format)
     local function select_module(module, filter_file_name)
        --assert(type(module) == "string")
        --assert(type(filter_module_name) == "function")

  10    local tree_manifests = manif.load_rocks_tree_manifests()
  10    if not tree_manifests then
***0       return nil
        end

  10    local providers = {}
        local initmodule
  11    for _, tree in ipairs(tree_manifests) do
  10       local entries = tree.manifest.modules[module]
  10       if entries then
   9          local n, v, f = add_providers(providers, entries, tree, module, filter_file_name)
   9          if n then
   9             return n, v, f
              end
           else
   1          initmodule = initmodule or module .. ".init"
   1          entries = tree.manifest.modules[initmodule]
   1          if entries then
***0             local n, v, f = add_providers(providers, entries, tree, initmodule, filter_file_name)
***0             if n then
***0                return n, v, f
                 end
              end
           end
        end

   1    if next(providers) then
***0       table.sort(providers, sort_versions)
***0       local first = providers[1]
***0       return first.name, first.version.string, first.module_name, first.tree
        end
     end

     --- Search for a module
     -- @param module string: module name (eg. "socket.core")
     -- @return string, string, string, (string or table):
     -- * name of the rock containing the module (eg. "luasocket")
     -- * version of the rock (eg. "2.0.2-1")
     -- * name of the module (eg. "socket.core", or "socket.core_2_0_2" if file is stored versioned).
     -- * tree of the module (string or table in `tree_manifests` format)
     local function pick_module(module)
        return
  20       select_module(module, function(file_name, name, version, tree, i)
   9          if i > 1 then
***0             file_name = path.versioned_name(file_name, "", name, version)
              end
   9          return path.path_to_module(file_name)
           end)
     end

     --- Return the pathname of the file that would be loaded for a module.
     -- @param module string: module name (eg. "socket.core")
     -- @return filename of the module (eg. "/usr/local/lib/lua/5.1/socket/core.so"),
     -- the rock name and the rock version.
***0 function loader.which(module)
***0    local rock_name, rock_version, file_name = select_module(module, path.which_i)
***0    return file_name, rock_name, rock_version
     end

     --- Package loader for LuaRocks support.
     -- A module is searched in installed rocks that match the
     -- current LuaRocks context. If module is not part of the
     -- context, or if a context has not yet been set, the module
     -- in the package with the highest version is used.
     -- @param module string: The module name, like in plain require().
     -- @return table: The module table (typically), like in plain
     -- require(). See <a href="http://www.lua.org/manual/5.1/manual.html#pdf-require">require()</a>
     -- in the Lua reference manual for details.
***0 function loader.luarocks_loader(module)
  10    local name, version, module_name = pick_module(module)
  10    if not name then
   1       return "No LuaRocks module found for "..module
        else
   9       loader.add_context(name, version)
   9       return call_other_loaders(module, name, version, module_name)
        end
     end

***0 table.insert(loaders, 1, loader.luarocks_loader)

***0 if is_clean then
***0    for modname, _ in pairs(package.loaded) do
***0       if modname:match("^luarocks%.") then
***0          package.loaded[modname] = nil
           end
        end
     end

***0 return loader

==============================================================================
Summary
==============================================================================

File                                                                                  Hits Missed Coverage
----------------------------------------------------------------------------------------------------------
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/dir.lua     31   13     70.45%
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/manif.lua   19   35     35.19%
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/path.lua    25   44     36.23%
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/core/persist.lua 14   24     36.84%
/home/runner/work/love-bed/love-bed/.luarocks/share/lua/5.4/luarocks/loader.lua       37   48     43.53%
----------------------------------------------------------------------------------------------------------
Total                                                                                 126  164    43.45%
